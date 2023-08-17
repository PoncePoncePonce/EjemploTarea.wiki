## Paginacion
### QueryParameters
Debemos crear una clase para especificar propiedades como el numero de pagina y el tamaño de la misma
```
public class QueryParameters
    {
        const int maxPageSize = 50;
        public int PageNumber { get; set; } = 1;
        private int _pageSize = 10;
        public int PageSize
        {
            get
            {
                return _pageSize;
            }
            set
            {
                _pageSize = (value > maxPageSize) ? maxPageSize : value;
            }
        }
    }
```
maxPageSize establece el tamaño maximo que puede tener la pagina, en este caso lo tenemos como 50.
PageNumber nos indica la pagina que queremos ver, por default la establecemos como 1
PageSize establece el tamaño de la pagina, es decir cuantas consultas mostrará.

Creamos la clase de PagedList

```
public class PagedList<T> : List<T>
    {
        public int CurrentPage { get; private set; }
        public int TotalPages { get; private set; }
        public int PageSize { get; private set; }
        public int TotalCount { get; private set; }

        public bool HasPrevious => CurrentPage > 1;
        public bool HasNext => CurrentPage < TotalPages;

        public PagedList(List<T> items, int count, int pageNumber, int pageSize)
        {
            TotalCount = count;
            PageSize = pageSize;
            CurrentPage = pageNumber;
            TotalPages = (int)Math.Ceiling(count / (double)pageSize);

            AddRange(items);
        }

        public static PagedList<T> ToPagedList(IQueryable<T> source, int pageNumber, int pageSize)
        {
            var count = source.Count();
            var items = source.Skip((pageNumber - 1) * pageSize).Take(pageSize).ToList();

            return new PagedList<T>(items, count, pageNumber, pageSize);
        }
    }
```

```
public PagedList<Persona> ConsultarPersonas(PersonaParameters parameters)
        {
            if(parameters.Name.IsNullOrEmpty() == false)
            {
                return PagedList<Persona>.ToPagedList(FindAll().Where(x => x.Edad > parameters.MinAge && x.Edad < parameters.MaxAge && x.Nombre.Contains(parameters.Name)), parameters.PageNumber, parameters.PageSize);
            }
            else
            {
                return PagedList<Persona>.ToPagedList(FindAll().Where(x => x.Edad > parameters.MinAge && x.Edad < parameters.MaxAge), parameters.PageNumber, parameters.PageSize);
            }
            
        }
```