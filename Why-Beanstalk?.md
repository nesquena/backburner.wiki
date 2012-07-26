Illya has an excellent blog post 
[Scalable Work Queues with Beanstalk](http://www.igvita.com/2010/05/20/scalable-work-queues-with-beanstalk/) and
Adam Wiggins posted [an excellent comparison](http://adam.heroku.com/past/2010/4/24/beanstalk_a_simple_and_fast_queueing_backend/).

You will quickly see that **beanstalkd** is an underrated but incredible project that is extremely well-suited as a job queue. 
Significantly better suited for this task then Redis or a database. Beanstalk is a simple, 
and a very fast work queue service rolled into a single binary - it is the memcached of work queues. 
Originally built to power the backend for the 'Causes' Facebook app, it is a mature and production ready open source project. 
[PostRank](http://www.postrank.com) uses beanstalk to reliably process millions of jobs a day.

A single instance of Beanstalk is perfectly capable of handling thousands of jobs a second (or more, depending on your job size) 
because it is an in-memory, event-driven system. Powered by libevent under the hood, 
it requires zero setup (launch and forget, ala memcached), optional log based persistence, an easily parsed ASCII protocol, 
and a rich set of tools for job management that go well beyond a simple FIFO work queue.

Beanstalk supports the following features natively, out of the box, without any questions asked:
 
 * **Parallel Queues** - Supports multiple work queues, which are created and deleted on demand.
 * **Reliable** - Beanstalk’s reserve, work, delete cycle, with a timeout on a job, means bad clients basically can't lose a job.
 * **Scheduling** - Delay enqueuing jobs by a specified interval to schedule processing later.
 * **Fast** - Beanstalkd is **significantly** [faster then alternatives](http://adam.heroku.com/past/2010/4/24/beanstalk_a_simple_and_fast_queueing_backend). Easily processes thousands of jobs a second.
 * **Priorities** - Specify a higher priority and those jobs will jump ahead to be processed first accordingly.
 * **Persistence** - Jobs are stored in memory for speed (ala memcached), but also logged to disk for safe keeping.
 * **Federation** - Fault-tolerance and horizontal scalability is provided the same way as Memcache - through federation by the client.
 * **Buried jobs** - When a job causes an error, you can bury it which keeps it around for later debugging and inspection.

Keep in mind that these features are supported out of the box with beanstalk and require no special code within this gem to support. 
In the end, **beanstalk is the ideal job queue** while also being ridiculously easy to install and setup.