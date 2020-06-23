# SimpleNote.Api
### Routing
The common routing path was specified as [Route("api/notes")] on the NoteController class so that we can append the route template at the end of "api/notes" for each HTTP method.

### Entity model and Dto
We use AutoMapper to perform the object-to-object mapping by creating a class named NoteProfile to configure the mapping.
We need to do the manual conversion if the corresponding name is different.  
Example `CreateMap<Note, NoteDto>().ForMember(dest => dest.UpdateTime, opt => opt.MapFrom(src => src.LastModified));`

### Pagination
To add the pagination then implement the pagination with the algorithm 
`query.Skip(parameters.PageSize * (parameters.PageNumber - 1)).Take(parameters.PageSize).ToListAsync();`

When user make a request with application/json, the paginated metadata doesn't belong to the representation of resources therefore it should not be part of respond body. Instead, it should be placed in custom header "X-Pagination". In order to perform this action,  we created a generic class "PagedList" to store the pages info then created the links with URLHelper

`var pageData = new`\
`{`\
     `totalCount = notes.TotalCount,`\
     `pageSize = notes.PageSize,`\
     `currentPage = notes.CurrentPage,`\
     `totalPages = notes.TotalPages,`\
     `previousPageLink,`\
     `nextPageLink`\
`};`\

`Response.Headers.Add("X-Pagination", JsonSerializer.Serialize(pageData,new JsonSerializerOptions { Encoder = JavaScriptEncoder.UnsafeRelaxedJsonEscaping }));`

### Filtering and searching 
We use attribute [FromQuery] to get the parameter from query string.  The search term is "search". Example for URL **https://localhost:5001/api/notes?search=Title%202**


 
### Sorting
It is easy if the number of preferences is 1 but in case we need to generate a LINQ code where the OrderBy count is more, then we need to use the concept of the dynamic query builder.
 


















