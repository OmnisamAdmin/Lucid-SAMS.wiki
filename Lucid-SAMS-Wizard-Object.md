# Lucid-SAMS Wizard Object
  (Currently Module One fields)

## Need to discuss
### Class
(This looks closer to our subjects than what classes do)
- type (State or SGB) this should probably be on the backend class object
- not sure how we pull room number here we would have to see where this subject is at that point in time. This introduced some obstacles as if classrooms are not locked down we might have multiple classes on the system that use the same room number. 
 

### Bus Routes
Bus routes required fields
- route
- departure time
- route description
- bus name
- responsible

I would imagine that you have a multitude of these objects as your school will have multiple buss routes.
Do we create a place in the school app to allow admins to capture bus routes or does this live on the wizard object?

### Bus Ticket
- route
- departure time
- route description
- bus name
- responsible
- start date
- end date
- price
- paid