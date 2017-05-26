#### Connect to MySQL
`$ mysql -u<user> -p<password> -h127.0.0.1 -P6606 [-D<db_name>]`

#### Show current user
`mysql> select user();`

#### Show current database
`mysql> select database();`

#### Show current time
`mysql> select now();`

#### Show table structure
`mysql> describe <table>;`

#### Convert unix time to human readable format
`mysql> select from_unixtime(123);`