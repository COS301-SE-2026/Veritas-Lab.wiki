## Domain Model




<img width="897" height="870" alt="DomainModel drawio" src="https://github.com/user-attachments/assets/ef55ad39-b4fb-41e6-a0e6-00319596b549" />

Cases is the entity that actually stores and manipulates case data (creating, fetching, adding/removing evidence, adding/reading comments). All USERS route through Authorization to verify identity and permissions before any action proceeds.  MediaRelay forwards the file to the appropriate MediaService, where it is analyzed  by either ImageService or PDFService depending on file type, and ImageService in turn relies on AIImageDetector to run the actual AI-generation detection model.