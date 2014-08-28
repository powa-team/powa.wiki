# POWA vs. The Badger 

## Comparing perfomance impact of pgBadger and POWA


### In a nutshell

__Universal Law__: Any performance monitoring tool will have a negative impact on the perfomance of what it's watching. The big question is to know wether or not your performance tool is worth its cost on performance. 

Speaking of PostgreSQL: If you want to use pgBadger you need to log all queries ( for instance by setting ``log_min_duration_statement = 0`` ) and you will experience the so-called "logging overhead". If you're using POWA to get real-time stats of your SQL traffic, it will also put more pressure on PostgreSQL and decrease it performance.

Basically our tests show that:

* With pgBadger, you may experience a decrease of -10% of the transaction per second (TPS) rate. This is not due to pgBadger itself but to the logging overhaed of PostgreSQL (see links below for more details)

* With POWA, you may experience a decrease of -2% and -6% of the transaction per second (TPS) rate.

## The benchmark

### Hardware

* Intel(R) Core(TM) i5-2520M CPU @ 2.50GHz 
* 8GB of RAM
* SSD drives
* shared_buffers = 1GB


### 3 scénarios

We defined scenarios 

* A : a PostgreSQL instance without any query logging and without POWA
* B : a PostgreSQL instance with ``log_min_duration_statement = 0``
* C : a PostgreSQL instance with POWA

### 2 test runs

* Test 1 = ``pgbench -i -s 100 pgbench``
* Test 2 = ``pgbench -i -s 10 pgbench``

We ran ``vacuumdb -f -z pgbench`` before each test

### Result

       |  A   | B   |  C
-------|----|------|----
Test 1 |foo | foo  | foo
Test 2 |bar | bar  | bar


![performance impact of pgBadger and POWA](https://raw.githubusercontent.com/dalibo/powa/gh-pages/img/powa_vs_pgbadger.png)


### Links

* http://www.depesz.com/2013/09/05/what-is-the-overhead-of-logging/
