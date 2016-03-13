FG internally use the following common data format. We assume the data has been or is being collected for an application that provides a number of different services, grouped in service classes. There are a total of K different service classes, for which data is collected either in time windows, or for each request, or both. The data format is a data structure with 6 rows and K + 1 columns. Each of the first K columns corresponds to a service class, while the last columns is reserved for overall data, disregarding the service class.

For each column k, the information in each row is the following:

1. Sampling interval (in milliseconds): holds the timestamps corresponding to the end of each sampling
interval. Assuming the data corresponds to N sampling intervals, column k in this first row
must have an array of size N.
2. Utilization (normalized between 0 and 1): holds the average CPU utilization for each sampling
window. Typically only overall CPU utilization is collected, thus only the column K +1 will hold
an array of size N, while the other columns will be empty.
3. Arrival times (in milliseconds): holds the timestamps of the arrival of each class-k request. In this
case, each column holds an array that can be of different size, as a different number of requests
may have arrived during the whole observation period.
4. Response times (in seconds): holds the observed response times (departure time minus arrival
time) of each request. The size of the arrays in each column can differ from each other, just as
with the arrival times.
5. Average response time (in seconds): holds the mean response time of the requests processed in
each sampling window. In this case each column holds an array of size N. If no requests of a
given class are processed in a sampling interval, the corresponding entry in the array is set to zero.
6. Throughput (in 1/second): holds the throughput observed for each service class in each sampling
window. The throughput is computed as the total number of requests processed in the sampling
interval, divided by the length of the interval (in seconds). Each column in this row holds an array
of size N.

Notice that rows 1, 2, 5, and 6, keep measures for each sampling window, so that each entry in these
columns holds an array of size N, where N is the number of sampling windows. Instead, rows 3 and 4
keep measurements for specific requests, and thus the entries in these rows holds arrays of variable size.
