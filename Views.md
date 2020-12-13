# Views

## Homepage
### Form fields
* (None)
### Methods
* `GET`

## Login
### Form fields
* **Company**
  * name/id: company
  * type: dropdown
  * data source: API:`/companies`
* **User name**
  * name/id: username
  * type: text
* **Password**
  * name/id: password
  * type: password
### Methods
* `GET`
* `POST`

## Dashboard
### Form fields
* (None)
### Other fields
* **Risks card**
  * Link to all risks
  * Link to own risks
  * Total risks
  * Total risk score
  * Unhandled risks
* **Controls card**
  * Link to all controls
  * Link to own controls
  * Controls average cost
* **Stats card**
  * Most common risk type
  * Average risk cost
  * Average severity
  * Average occurence
  * Average control detection
  * NPR
* **Tasks card**
  * Open tasks
### Methods
* `GET`
* `POST`