## Paginacion
### QueryParameters
Debemos crear una clase para especificar propiedades como el numero de pagina y el tamaño de la misma
`public class QueryParameters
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
    }`
maxPageSize establece el tamaño maximo que puede tener la pagina, en este caso lo tenemos como 50.
PageNumber nos indica la pagina que queremos ver, por default la establecemos como 1