Documentation and detailed usage for the API.

Importing:
```python
from alapi import alapi
```

### **get_event(**_event_id, customer_id, username, password[, to_json=False]_**)**  

Retrieve a single event object from Alert Logic  
 
  _event_id_: event ID to be retrieved  
  _customer_id_: customer ID for whom the even belongs to  
  _username_: to log into Alert Logic UI  
  _password_: Alert Logic UI  
  _to_json_: Rather than returning an Event object, a JSON structure is returned instead  

**returns**: an Event object (see Event Object)  

```python
event = alapi.get_event(event_id, customer_id, username, password)
print event

# alternatively as json
print event.to_json()

or

event_json = alapi.get_event(event_id, customer_id, username, password, to_json=True)
print event_json
```


***


### **get_events(**_event_id, customer_id, username, password[, to_json=False]_**)**  

Retrieve multiple single event object from Alert Logic  
 
  _event_id_: event ID to be retrieved  
  _customer_id_: customer ID for whom the even belongs to  
  _username_: to log into Alert Logic UI  
  _password_: Alert Logic UI  
  _to_json_: Rather than returning a dictionary of Event objects, a dictionary of JSON structured Events is returned instead  

**returns**: a dictionary of Event object (see Event Object) 


***


### **get_incident(**_incident_id, customer_id, api_key, username, password[, to_json=False]_**)**  

Retrieve a single Incident object from Alert Logic  
 
  _incident_id_: incident ID to be retrieved  
  _customer_id_: customer ID for whom the even belongs to  
  _api_key_: API key for customer  
  _username_: to log into Alert Logic UI  
  _password_: Alert Logic UI  
  _to_json_: Rather than returning an Incident object, a JSON structure is returned instead  

**returns**: an Incident object (see Incident Object) 


***


### **get_incidents(**_incident_id, customer_id, api_key, username, password[, to_json=False]_**)**  

Retrieve multiple Incident objects from Alert Logic  
 
  _incident_id_: incident ID to be retrieved  
  _customer_id_: customer ID for whom the even belongs to  
  _api_key_: API key for customer  
  _username_: to log into Alert Logic UI  
  _password_: Alert Logic UI  
  _to_json_: Rather than returning a dictionary of Incident objects, a dictionary of JSON structured Incidents is returned instead    

**returns**: a dictionary of Incident object (see Incident Object) 


