## Configuring Organizations

An Organization within Libriscan represents a real-world group that will work with the application, such as a library or museum. If you have multiple groups using the system, each one should have its own Organization record. Ultimately, every document within Libriscan must belong to an organization, and users are granted access to them through their specific user/organization roles.

You create and manage Organizations through Libriscan’s backend Admin interface. There are only a few fields to enter:

- Name: The full name of the organization
- Short Name: An abbreviated/initialized name for the organization. This is used to construct the URLs for the organization’s records, so each one must be unique. Each can be up to 10 characters long, and cannot contain whitespace.
- City and State: The organization’s location. As of v1.0, Libriscan does not support non-US locations; however, these fields are only for reference and have no functional impact.
- Primary: Indicates that this organization is responsible for hosting and managing the application. Only one organization in the system can be marked primary. More information below.
- Contact: An email address where users can reach the organization for support or other questions.

<img width="1212" height="438" alt="image" src="https://github.com/user-attachments/assets/7680f780-8a38-409c-bc1a-329454a2c27a" />

### Primary
The first organization you should configure in Libriscan is a primary organization. This will represent the organization that is responsible for maintaining the application and its infrastructure.

The primary organization can have collections and documents, such as when a library is hosting the application on its own, but the system does not require it. For example, if your instance of Libriscan is managed by a library consortium, that would be configured as the primary organization, and the individual libraries within the consortium would each have their own records. 

There’s not much functionality enabled in v1.0 by being the primary organization. Currently, it’s mainly used to provide a support contact for users when they encounter system-level issues.

## Cloud service

