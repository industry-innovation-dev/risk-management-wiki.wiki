# Application endpoint details
## Root
* **URL:** `/`
* **Name:** Homepage
* **Methods:** `GET`
* **URL Parameters:** None
* **View:** homepage
### Data
None

## Login
* **URL:** `/login`
* **Name:** Login
* **Methods:** `GET`, `POST`
* **URL Parameters:** None
* **View:** login
### Data
* **GET** -> API: /companies
* **POST** -> API: ??

## Dashboard
* **URL:** `/dashboard`
* **Name:** Dashboard
* **Methods**: `GET`
* **URL Parameters:** None
* **Cookies:** Company, User
* **View:** dashboard
### Data
* **GET** -> ??

## Company risks
* **URL:** `/dashboard/risks`
* **Name:** Company risks
* **Methods**: `GET`
* **URL Parameters:** None
* **Cookies:** Company, User
* **View**: risk_list
### Data
* **GET** -> ??

## All available risks
* **URL:** `/risks/all`
* **Name:** All risks
* **Methods**: `GET`
* **URL Parameters:** None
* **Cookies:** Company, User
* **View**: risk_list
### Data
* **GET** -> ??

## Risk details
* **URL:** `/risks/<id>`
* **Name:** Risk details
* **Methods**: `GET`
* **URL Parameters:** id
* **Cookies:** Company, User
* **View**: risk_details
### Data
* **GET** -> ??
* **POST** -> ??

## Create risk
* **URL:** `/risks/create`
* **Name:** Risk details
* **Methods**: `GET`, `POST`
* **URL Parameters:** None
* **Cookies:** Company, User
* **View**: create_risk
### Data
* **GET** -> ??
* **POST** -> ??

## Suggested controls
* **URL:** `/risks/<id>/controls`
* **Name:** Risk details
* **Methods**: `GET`, `PATCH`
* **URL Parameters:** id
* **Cookies:** Company, User
* **View**: controls_list
### Data
* **GET** -> ??
* **POST** -> ??

## Company controls
* **URL:** `/dashboard/controls`
* **Name:** Risk details
* **Methods**: `GET`
* **URL Parameters:** None
* **Cookies:** Company, User
* **View**: controls_list
### Data
* **GET** -> ??
* **POST** -> ??

## Create control
* **URL:** `/controls/create`
* **Name:** Create control
* **Methods**: `GET`, `POST`
* **URL Parameters:** None
* **Cookies:** Company, User
* **View**: create_control
### Data
* **GET** -> ??
* **POST** -> ??

## Control details
* **URL:** `/controls/<id>`
* **Name:** Control details
* **Methods**: `GET`, `POST`
* **URL Parameters:** id
* **Cookies:** Company, User
* **View**: control_details
### Data
* **GET** -> ??
* **POST** -> ??