> [!NOTE]
> Attributes and methods described in this section are available on all jArchi ArchiMate Object instances

## Contents
[.specialization()](#specialization)  

---

### .specialization

Get/set the specialization for an object or concept. The specialization should have been created first. 

```js
var specialization = model.createSpecialization("Oscar", "business-actor", image);
object.specialization = "Oscar";
var specializationName = object.specialization;
```

Note - a specialization is assigned to a concept by its name, not the `Specialization` object.