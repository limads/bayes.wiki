# Default abstractions

## Tabular data

Data coming from a tabular data source such as CSV files or relational databases can promptly be loaded by converting into `bayes::data::Table`:

```rust
// Loading from CSV-formatted standard input (stdin):
let tbl = Table::load(env::stdin());

// Loading from CSV-formatted file:
let tbl = Table::load(File::open("data.csv")?);

// Loading from a Sqlite database:
let rows = conn.query("select * from data;");
let tbl : Table = rows.try_into()?;

// Loading from a PostgreSQL database:
let rows : Vec<Row> = conn.query("select * from data;")?;
let tbl : Table = rows.try_into()?;
```

Table basically wraps a DMatrix<f64> with observations over the rows and offer easy indexing by column name. While Table variables are contiguous over memory (Table wraps a dynamic matrix), implementors of Sample do not have this requirement. Sample can be implemented for variable-contiguous, observation-contiguous or sparse objects.

Generic tabular data sources are any bayes::data::Sample implementors. The type Vec<T>, for any T which implements IntoIterator<&f64> also implement sample, so if your type implements IntoIterator<&f64> (i.e. it can be interpreted as a row of double-precision records) trait, it automatically can interface with the crate's abstractions to calculate log-probabilities, sampling, metric measurements, etc.

## Time series and image data

Time series data and image data are implementors of bayes::data::Signal. Signals are always memory-contiguous (packed) representations such as Vec<T>; DVector<T> or DMatrix<T>. The defining characteristic of signal is that they have a source from which they are downsampled, and into which they may be upsampled. Downsampling/Upsampling with step one means a data copy or data conversion. This downsampling helps keeping the data in a reasonable size for double-precision or single-precision basis expansion algorithms.

