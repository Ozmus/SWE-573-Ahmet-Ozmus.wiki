# Description

In this wiki page information gathered from the elicitation process is used to shape requirements. (https://github.com/Ozmus/SWE-573-Ahmet-Ozmus/wiki/Requirement-Elicitation-Process-of-Community-Information-Technology)

# Glossary

* System: The backend system that controls the application.
* User: Someone that uses the application.
* Community: Community is a concept that users come together around shared interests, goals, or activities to interact, collaborate, and support one another on the application.

# Requirements

## Functional Requirements 

### Log In Requirements

* L1. The system shall provide registration to the application with email and password
* L2. The system shall provide log in mechanism using email and password

### Authentication and Authorisation

* A1. Password shall be encrypted
* A2. User shall be able to execute actions according to his/her user role


### Community Requirements

* C1. While a community created, the system shall provide a default content template
* C2. When a user posts a content in that community, the system shall create the content in that community
* C3. While a community's privacy policy is public, any user shall be able to enter the community.
* C4. While a community's privacy policy is private, only users who is invited shall be able to enter the community.
* C5. Community page shall include description and followers informations of that community.
* C6. A community shall include specific content types for itself.

### User Requirements

* U1. The user shall be able to create a community by a unique name, description, and a privacy policy (public or private)
* U2. When a user creates a community the system shall assign the user as the creator of that community
* U3. The user shall be able to follow communities whose privacy status is public.
* U4. The user shall see the contents of communities that he/she follows on the home page.
* U5. While a user does not have any community, the user shall see the contents of popular communities on the home page.
* U6. The user shall be able to up vote or down vote the contents which he/she has access.
* U7. The user shall be able to comment the contents which he/she has access.
* U8. The user shall be able to follow the other users.
* U9. The user shall be able to leave the community.
* U10. The user shall be able to unfollow the users.


### Managements Requirements

* M1. When an owner or moderator assign a user as moderator the system shall assign moderator role to that user for that specific community
* M2. When an owner assigns a user as owner the system shall assign owner role to that user for that specific community
* M3. If an owner tries to kick another owner in that community then the system shall show an error message 
* M4. If a moderator tries to kick another moderator in that community then the system shall show an error message 
* M5. When an owner or moderator kick a user the system shall delete the user from that community
* M6. When an owner kick a moderator in that community the system shall delete the user from that community
* M7. When an owner retrieve a moderator's role the system shall delete the user's moderator role in that community
* M8. A moderator or owner shall be able to create new content type with specifying its fields (name as text and value as w3c data types).
* M9. A moderator or owner shall be able to delete a content type which already exist in the community.
* M10. A moderator or owner shall be able to edit a content type with specifying its new fields (name as text and value as w3c data types) or deleting existing fields.
* M11. While community's privacy status is private, a moderator or creator shall be able to invite users using their email addresses.
* M12. If there is only one owner in a community then the system shall not allow the owner to leave the community.
* M13. The creator shall be able to archive the community. Contents will be still available, yet no new posts will be allowed.
* M14. The creator shall be able to unarchive an archived community.
* M15. The creator or moderator shall be able to delete posts which posted in community.
* M16. The creator or moderator shall be able to edit community description.

### Search Requirements

* S1. The user shall be able to search contents on home page with including at least one of the community name, content title, content type, and user name of the poster information.
* S2. The creator or moderator shall be able to search users on management page  with including at least one of user email address, and user name.
* S3. The creator or moderator shall be able to search content types on management page  with including content type name.
* S4. The user shall be able to search followers with username.






