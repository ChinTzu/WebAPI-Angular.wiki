# SimpleNote.Api
### Routing
The common routing path was specified as [Route("api/notes")] on the NoteController class so that we can append the route template at the end of "api/notes" for each HTTP method.

### Entity model and Dto
Use Auto Mapper to perform the object-to-object mapping. Create NoteProfile class to configure the mapping.
Use manual conversion if the corresponding name is different...   
```CreateMap<Note, NoteDto>().ForMember(dest => dest.UpdateTime, opt => opt.MapFrom(src => src.LastModified));```

### Filtering and searching 
Use attribute [FromQuery] to get the parameter from query string.  The search term is "search". Example URL **https://localhost:5001/api/notes?search=Title%202**
 
### 
 


















