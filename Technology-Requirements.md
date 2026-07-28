## Technology Requirements:

Technology | Use | Justification
|---|---|---|
|Next.js|Frontend|Next.js was selected because it is familiar to the development team and provides a structured framework for building modern web applications. It supports reusable components, routing and server-side capabilities which improves maintainability and development productivity. It is open source which supports our requirement of prioritising free/open source software and technologies|
|Python|Backend and ML|Python was selected for its readability, large ecosystem and support for ML. It is open source which supports our requirement of prioritising free/open source software and technologies.|
|FastAPI|Backend API Framework|FastAPI was selected because it is a high-performance framework for developing APIs in Python, which is the language of other software/technologies of the Backend. It also supports asynchronous functionality. It is open source which supports our requirement of prioritising open source/free software and technologies.|
|PostgreSQL|Relational Database|PostgreSQL was selected because it is familiar to the development team and is a reliable RDBMS (Relational Database Management System). It supports structured data, relationships, contraints and JSONB. It suites our systems needs for storing Users, Cases, Reports and Comments. It is open source which supports our requirement of prioritising open source/free software and technologies.|
|Cloudflare R2|Object Storage|Clouflare R2 was selected to provide scalable object storage for the uploaded media files (Images, PDFs, Videos, etc.). Its S3 compatible APIs also integrate seamlessly with Python libraries. Its free-tier supports our requirement for prioritizing free/open source software and technologies.|
|PyTorch|Machine Learning|PyTorch was selected for the development of classification models for the various media files supported by the system. Being a Python library, it integrates seamlessly with the Backend. It supports and simplifies neural networks and media processing. PyTorch is open source which supports our requirement of prioritising open source/free software and technologes.|
|Docker|Containerisation and Deployment|Docker was selected for the teams familiarity with it and the consistent, isolated environment it provides for the system. Containerism helps solve environment specific config issues. Docker is also a popular software for deployment and allows the team to deploy consistently for development and production. Docker is also a free software which supports our requirement to prioritise free/open source software and technologies.|
|Jest||
|PyTest||
|PlayWright||
