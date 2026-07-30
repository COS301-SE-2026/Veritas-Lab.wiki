## Non-Functional Requirements

### Security:
+ Passwords are hashed and salted using bcrypt.
+ Sensitive information should not be transmitted using URL query parameters.
+ Role based access to ensure only authorised users can access confidential information.
+ JWT tokens for authorisation.

### Reliability:
+ A "Good" Reliability rating or higher should be maintained on GitHub Security and Quality.
+ Overall testing coverage should be at least 85% to improve Reliability.

### Maintainability:
+ A "Good" rating or higher on GitHub Security and Quality.

### Usability:
+ A rating of 80% or higher on Google Lighthouse.

### Availability: 
+ A GitHub action should periodically ping the system to every hour to verify its availability.

