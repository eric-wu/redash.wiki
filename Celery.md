From re:dash version 0.4, we switched to using [Celery](http://www.celeryproject.org/) for background workers. Few things to note when setting your workers:

* For most setups, using the following command will be enough: `bin/run celery worker --app=redash.worker --beat -Qqueries,celery,scheduled_queries` - it starts the celery workers with the re:dash celery "app" instance, the default queues and the scheduler. The scheduler is used for tasks like refreshing scheduled queries.
* By default Celery starts with numb of workers equal to the numbers of CPU cores your machine has. Because most jobs will be I/O bound, you can change this to increase the number of workers (using the `-c` switch).
* To avoid memory leaks due to large data sets loaded in some of the query executions, you can set the number of tasks each worker will execute before being recycled with the `--maxtasksperchild` option.
* In most cases the default setup is enough, but if needed, each data source can be configured which queue to use for executing user queries (default: `queries`) and which one to use for scheduled queries (default: `scheduled_queries`).

### Monitoring

re:dash no longer monitors the workers and job execution, to monitor Celery you can either use the CLI tools or the [Celery Flower](https://github.com/mher/flower) project.