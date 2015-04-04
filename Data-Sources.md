Data source configuration is specified in the `data-source-api` object of the config file. Matchmaker currently only has the `SQLDataSourceAPI` class - for connecting to SQL databases. 

Any class implementing the `DataSourceAPI` interface can be used as a data source. You need to specify a `params` object which contains the necessary parameters required by your data source.

### SQLDataSourceAPI
Database connection details are specified in the `params.connection` object. Table definitions are stored in `params.tables`, and the mappings from your data source fields to matchmaker's attributes are defined in `params.mappings`.

Each matchmaker attribute can be mapped to one or more data source fields from the same or different tables. See the [sample config file](https://github.com/swamikevala/matchmaker/blob/master/config.json) for details.

