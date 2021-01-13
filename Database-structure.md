# Database structure
## Users collection
* Name
  * String
* Password
  * String
* Role
  * String -> ['ADMIN', 'USER']

## Companies collection
* Name
  * String
* Sector
  * String
* Location
  * Dictionary
    * Country
    * State
    * City
* Size
  * String
* Risks
  * List
    * ObjectId
* Controls
  * List
    * ObjectId
* Users
  * List
    * ObjectId
* Processes
  * List
    * String

## Risks collection
* Name
  * String
* Description
  * String
* Impacted sectors
  * List
    * String
* Level
  * Integer
* Type
  * String
* Potential effect
  * String
* Cost
  * String
* Severity
  * Integer
* Additional controls
  * List
    * ObjectId
* Potential causes
  * List
    * String
* Occurence
  * Integer
* Tags
  * List
## Controls collection
* Name
  * String
* Description
  * String
* Cost
  * String
* Detection mechanisms
  * String
* Detection
  * Integer
* NPR (Deprecated)
  * Integer
* Related risks
  * List
    * ObjectId
* Efficacy
    * String -> ['Alto', 'Medio', 'Bajo']
* Responsible
    * Dictionary
        * Name -> String
        * Email -> String
* Process
    * String
* Status
    * String -> ['Implementado', 'Pendiente', 'Reemplazado']

## Tasks collection
* Title
  * String
* Responsible
  * Object
    * name -> String
    * email -> String
* Status
  * String -> ['Completed', 'Pending']
* Due date
  * Date
* Completion date
  * Date -> (_updated)
* Comments
  * String
* Related control
  * ObjectId
* Company
  * ObjectId