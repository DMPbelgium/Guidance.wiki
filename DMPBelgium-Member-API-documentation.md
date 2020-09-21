## Authentication

Access to the DMPonline.be Member API is requires authentication.
First, request credentials for your software client via <info@dmponline.be>


## Overview

Via the Member API you can extract all the information from the database for plans within your DMPonline.be organisation. There is no access across research organisations.

Each DMP is [expressed in schema.org](https://github.com/DMPbelgium/Guidance/wiki/Hierarchy-inside-the-DMP) and all details from the database are included:

- plan details
- users & roles
- template chosen (version)
- for all stages
  - all questions
    - default answers & answer options
    - marker if content is empty (question unanswered)
    - guidance
  - all content in the answer area (with user & timestamp)
    - including comments (with user & timestamp)

This data is generated once a day and made available with a [JSONAPI framework](https://github.com/DMPbelgium/Guidance/wiki/JSONAPI-starting-point) that allows automated harvesting.




