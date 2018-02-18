You will find the structure of the endpoints and links for the current and future versions of the API
# API versions
**Table of Contents**
<!--ts-->
* [V1](#v1)
<!--ts-->
# V1
This is Cheetah API V1 definition
## Definition
`HTTP_METHOD /v1/<entity>/(action|parameter)*/(param/)*`
### Examples
Get team list
`GET /v1/team/`

Get a user information
`GET /v1/user/user_id`

Login
`POST /v1/login`

Add user to team
`GET /v1/team/adduser/team_id/user_id`