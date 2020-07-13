# SimpleNote.Api
### Routing
The common routing path was specified as [Route("api/notes")] on the NoteController class so that we can append the route template at the end of "api/notes" for each HTTP method.

### Entity model and Dto
We use AutoMapper to perform the object-to-object mapping by creating a class named NoteProfile to configure the mapping.
We need to do the manual conversion if the corresponding name is different.  
Example `CreateMap<Note, NoteDto>().ForMember(dest => dest.UpdateTime, opt => opt.MapFrom(src => src.LastModified));`

### Pagination
We implement the pagination with the algorithm 
`query.Skip(parameters.PageSize * (parameters.PageNumber - 1)).Take(parameters.PageSize).ToListAsync();`

When user make a request with application/json, the paginated metadata is not part of respond body because it doesn't belong to the representation of resources. Instead, metadata should be placed in custom header "X-Pagination". Therefore We created a generic class `PagedList<T>` to store the pages info with the links and then set the respond header with pageData.

`var pageData = new`\
`{`\
     `totalCount = notes.TotalCount,`\
     `pageSize = notes.PageSize,`\
     `currentPage = notes.CurrentPage,`\
     `totalPages = notes.TotalPages,`\
     `previousPageLink,`\
     `nextPageLink`\
`};`

`Response.Headers.Add("X-Pagination", JsonSerializer.Serialize(pageData,new JsonSerializerOptions { Encoder = JavaScriptEncoder.UnsafeRelaxedJsonEscaping }));`

### Filtering and searching 
We use model binding attribute [FromQuery] to get the parameter from query string.  The search term is "search". Example for URL **https://localhost:5001/api/notes?search=Title%202**

### Sorting
We use "System.Linq.Dynamic.Core" to implement the dynamic sorting based on user preference so there is no need to hard-coded with the selection control statement. 

Before that, we need to solve the problem of mapping between resource model and entity model. Since each sort request has two attributes (name and asc/desc),  we first create a MappedProperty class 
`public class MappedProperty`\
`{`\
   `public string Name { get; set; }`\
   `public bool Revert { get; set; }`\
`} `

then mapped them together as dictionary
 
`new Dictionary<string, List<MappedProperty>>(StringComparer.OrdinalIgnoreCase){`\
   `[nameof(NoteDto.Title)] = new List<MappedProperty>{new MappedProperty{ Name = nameof(Note.Title), Revert = false}},`\
   `[nameof(NoteDto.Body)] = new List<MappedProperty>{new MappedProperty{ Name = nameof(Note.Body), Revert = false}},`\
   `[nameof(NoteDto.Username)] = new List<MappedProperty>{new MappedProperty{ Name = nameof(Note.Username), Revert = false}}})`

Finally, inject the PropertyMapping dictionary into IQueryable extension method. 

### Data Shaping
Data Shaping enables the API consumer to select (shape) the data by choosing the fields through the query string.
We do this for single data and collection data . First We add a property `public string Fields { get; set; }` in class NoteDtoParameters. Next on, create extension method that able to return ExpandoObject for Enumerable class and Object class.    

### Hateoas and vendor-specific MIME types
To create hateoas, we define the LinkDto class and then create the links for every resources via URLHelper.  

`{`
    `"id": 1,`
    `"title": "Title 1",`
    `"body": "Body 1 Quickly capture what's on your mind and get a reminder later at the right place or time",`
    `"username": "John",`
    `"updateTime": "2020-06-22T16:39:24.4259433",`
    `"remark": null,`
    `"links": [`
        `{`
            `"href": "https://localhost:5001/api/notes/1",`
            `"rel": "self",`
            `"method": "GET"`
        `},`
        `{`
            `"href": "https://localhost:5001/api/notes/1",`
            `"rel": "delete_note",`
            `"method": "DELETE"`
        `}`
    `]`
`}`

Since we have modified the way resources are presented as application/json, we should use vendor-specific MIME types for the content type. We indicate that this is a vnd `("Accept", "application/vnd.mycompany.hateoas+json")` at the action method.  Don't forget to configure the MIME types at configureService\
`var newtonSoftJsonOutputFormatter = config.OutputFormatters.OfType<NewtonsoftJsonOutputFormatter>()?.FirstOrDefault();`
                `newtonSoftJsonOutputFormatter?.SupportedMediaTypes.Add("application/vnd.mycompany.hateoas+json");`
