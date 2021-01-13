# Application endpoint details
## Root
* **URL:** `/`
* **Name:** home
* **Methods:** `GET`
* **URL Parameters:** None
* **View:** homepage
### Data
None

## Login
* **URL:** `/login`
* **Name:** login
* **Methods:** `GET`, `POST`
* **URL Parameters:** None
* **View:** login
### Data
* **GET** -> API: /companies
* **POST** -> API: ??

## Logout
* **URL:** `/logout`
* **Name:** logout
* **Methods:** `GET`
* **URL Parameters:** None
* **View:** homepage
### Data
None

## Dashboard
* **URL:** `/dashboard`
* **Name:** dashboard
* **Methods**: `GET`
* **URL Parameters:** None
* **Cookies:** Company, User
* **View:** dashboard
### Data
* **GET** -> ??

## Company risks
* **URL:** `/dashboard/risks`
* **Name:** dashboard_risks
* **Methods**: `GET`
* **URL Parameters:** None
* **Cookies:** Company, User
* **View**: risk_list
### Data
* **GET** -> ??

## All available risks
* **URL:** `/risks/all`
* **Name:** all_risks
* **Methods**: `GET`
* **URL Parameters:** None
* **Cookies:** Company, User
* **View**: risk_list
### Data
* **GET** -> ??

## Risk details
* **URL:** `/risks/<id>`
* **Name:** risk_details
* **Methods**: `GET`
* **URL Parameters:** id
* **Cookies:** Company, User
* **View**: risk_details
### Data
* **GET** -> ??
* **POST** -> ??

## Create risk
* **URL:** `/risks/create`
* **Name:** create_risk
* **Methods**: `GET`, `POST`
* **URL Parameters:** None
* **Cookies:** Company, User
* **View**: create_risk
### Data
* **GET** -> ??
* **POST** -> ??

## Suggested controls
* **URL:** `/risks/<id>/controls`
* **Name:** risk_controls
* **Methods**: `GET`, `PATCH`
* **URL Parameters:** id
* **Cookies:** Company, User
* **View**: controls_list
### Data
* **GET** -> ??
* **POST** -> ??

## Company controls
* **URL:** `/dashboard/controls`
* **Name:** dashboard_controls
* **Methods**: `GET`
* **URL Parameters:** None
* **Cookies:** Company, User
* **View**: controls_list
### Data
* **GET** -> ??
* **POST** -> ??

## Create control
* **URL:** `/controls/create`
* **Name:** create_control
* **Methods**: `GET`, `POST`
* **URL Parameters:** None
* **Cookies:** Company, User
* **View**: create_control
### Data
* **GET** -> ??
* **POST** -> ??

## Control details
* **URL:** `/controls/<id>`
* **Name:** control_details
* **Methods**: `GET`, `POST`
* **URL Parameters:** id
* **Cookies:** Company, User
* **View**: control_details
### Data
* **GET** -> ??
* **POST** -> ??