## Extractors

You can create a new extractor for any external service that can take an image saved in your media storage as input and return a text response, as long as a few things are true:
- The service has an API that can be called programmatically within Python. This is probably a REST API for a cloud service, but a Python library can work too.
- The response is broken out into discrete objects representing each identified word.
- Each word object has spatial data representing where it is found in the image; you will need to be able to convert that into the top-left and bottom-right corners of the word’s bounding box, expressed as percentages of the page size.
- Each word has a line number and position, or you can derive them from other data in the response.

### Methods
New extractors are subclasses of `biblios.services.extractors.BaseExtractor`. Running extraction calls `Extractor.get_words()`, which should not be overridden. It uses the following methods in this order:
1. `__get_extraction__() -> response: list[items]` \*
   - Responsible for submitting the Page image to an external service and receiving the response.
   - You **must** provide this method. 
   - Return a list of items from the response but do not perform any processing on them. 
2. `__filter__(response: list[items]) -> tuple[list[words], list[lines], list[others]]`
   - Responsible for separating word and line objects in the response from anything else the external service provides. 
   - Must return a list of words; may return a list of line objects and a list of any other objects you want to retain, or an empty list for either if your service does not provide them.
3. `__process_lines__(lines: list[lines]) -> any container type`
   - Responsible for any processing that should take place to make line objects usable for your extraction process. 
   - The AWS extractor uses this method to reverse Textract’s line:word relationships, for example. 
   - Must return a container but in whatever format is appropriate for your needs.
4. `__process_others__(lines: list[others]) -> any container type`
   - Responsible for any processing that should take place to make the non-word, non-line objects usable for your extraction process. 
   - Must return a container but in whatever format is appropriate for your needs.
5. `__generate_line_numbers__(container[lines]) -> list[int]`
   - Responsible for creating the list of line numbers that each text block will be placed in. 
   - The input is taken from the output from `__process_lines__`. You must generate a list of distinct line numbers based on the actual observed values. 
   - Must return a sorted list of those values.
6. `__clean_block__(str: word) -> TextBlock`
   - Responsible for safely creating a new TextBlock from a word object. 
   - **Do not override this method**. It’s a wrapper for the next method that performs universal safety transformations that are required for any service.
7. `__create_text_block__(Object: word) -> TextBlock` 
   - Responsible for the actual generation of a TextBlock from a word object. 
   - You **must** provide this method.
   - You must perform any field-level transformation logic here. 
   - Note that spelling suggestions are generated already available to you as `self.spelling_candidates[‘word’]`.
   - Must return a new unsaved instance of a TextBlock. (Note that the base method does not do this, but any subclass must.)

Only the `__get_extraction__` and `__create_text_block__` are strictly required. You can provide the other methods as appropriate depending on what transformations are helpful to perform outside of the individual word object.

### Missing Data
Depending on your extraction service, you might not have every field required to create a TextBlock.
- The `text_type` and `confidence` fields do not have a strong functional impact and can be set arbitrarily if your service does not provide equivalent data in the response.
- The `line` and `number` fields can have an impact on page editing functionality and text exports, and you should attempt to infer values for them if the service does not provide them. Having absolute values is functionally less important than their relative values to each other -- if your sequence of word positions on a line is 3, 8, 42, the words will be placed consecutively without gaps in the text.
- The four coordinate fields (`geo_x_0`, etc.) are critical for PDF export. You will not be able to render text-accurate PDFs without these, but word editing and text export should still work. Be sure to transform them from absolute to relative units if necessary.

## Suggestions
todo

## Exporters
### PDF
`biblios.services.exporters.export_pdf(doc: Document, use_image: Bool)`

The `export_pdf()` function converts the Page and TextBlock data of a Document into a text-searchable PDF.

It requires the Document as its input and a boolean `use_image` parameter, which by default is True. When `use_image` is True, the output includes the page image files, and the text is not visibly rendered. When it is False, the output does not include the page images and the text is visible.

Internally, `export_pdf()` uses the pymupdf library to handle the mechanics of PDF construction.

#### PDF object
The function creates a blank new PDF object, then loops through each Page in the document in number order and does the following:

1. Add a new Page to the end of PDF, following the Page’s image size. This is the case even if `use_image` is False. 
2. If `use_image` is True, the image is inserted onto the PDF page.
3. All TextBlocks (words) on the Page object that have a `print_control` status of ‘Include’ are added.

#### Text Layout
The TextBlock object contains the spatial position of the word, in the form of the top-left and bottom-right (x,y) coordinates of its bounding box in relative units. The top-left corner is the origin, not the bottom-left. For example, a TextBlock’s top-left (x,y) pair might be, after rounding, (0.891, 0.963), which indicates that this point is found at 89.1% of the page width and 96.3% of the page height – near the bottom right of the page. 

The relative positions are converted to absolute positions (in points) using the page size.

The TextBlock object does not contain a font size for the word, so it must be calculated at run time. This ensures that when a word is selected in the PDF, the highlighting visually lines up with the text. This is the process:

1. Find the absolute width of the word by subtracting the leftmost X value from the rightmost, and round to the nearest integer.
2. Divide this by the number of characters in the word. This gives the width in points required for each character in order to fill the bounding box from side to side.
3. The fonts will be rendered in monospace Courier, and the height:width ratio of that font is roughly 1.67:1. So the font size is the character width * 1.67.

For example, the word ‘assign’ might have a bounding box from x=432 to x=534, which is a lateral size of 102 points. There are six characters in the word, so each one must be 102/6 = 17 points wide in order to fill the bounding box. The Courier font size closest to that is 17 * 1.6 = 27. 

Each word is rendered on the page as text, using its spatial position, the calculated font size, and the correct PDF render mode determined by `use_image` (0 when the text should be visible in the output, 3 when it should be invisible).

The method Pymupdf uses to render the text starts from the bottom-left corner rather than the top-left that the TextBlock has. To determine the correct starting point, we add the font size to the top Y coordinate, which offsets it down. We do have the bottom Y coordinate from the bottom-right corner, but can’t use it for this: characters with descenders that go below the body (like “g” or “p”) push the word’s bounding box further down than the actual text line should be.

#### Output
After all pages have been created and all words have been rendered, the PDF object is saved to an IO buffer, and returned as a Django FileResponse for the user to download.

### Text
`biblios.services.exporters.export_text(doc: Document)`

The `export_text()` function converts the Page and TextBlock data of a Document into a plain-text file. It requires the Document as its input.

The function loops through each Page in the Document. For each one, it collects a list of each TextBlock that has a `print_control` status of 'Include', and inserts a newline when it detects that the current word has a new value of `line` from the prior one. Once all the words have been collected, they are concatenated using Python's standard `str.join` method. 

#### Output
The full concatenated string is saved to an IO buffer and returned as a Django FileResponse for the user to download.