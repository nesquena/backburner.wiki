## How does backburner compare to resque or delayed_job or sidekiq?

All of these libraries share a similar goal with Backburner which is reliable asynchronous message processing, yet they all tackle the solution differently:

1. delayed_job uses your SQL database for storage and processes messages in a single-threaded process.  It's simple to set up but the performance and scalability aren't great because databases are not well-suited as work queues. 
1. resque uses redis for storage and processes messages in a single-threaded process.  The redis requirement makes it a little more difficult to set up, compared to delayed_job, but redis is far better as a queue than a SQL database.  Being single-threaded means that processing 20 messages in parallel requires 20 processes, which can take a lot of memory.
1. sidekiq uses redis for storage and processes messages in a multi-threaded process.  It's just as easy to set up as resque but more efficient in terms of raw processing speed.  Your worker code does need to be thread-safe.
1. backburner uses [beanstalkd](http://kr.github.com/beanstalkd) for efficient and reliable message processing. backburner has support for multiple worker processing strategies including a threaded (like sidekiq) or forking (like resque). It's incredibly easy to setup and benefits from using beanstalkd which is a [better work queue](https://github.com/nesquena/backburner/wiki/Why-Beanstalk) than redis or SQL.


## Does backburner work with [IronMQ](http://www.iron.io/mq) and Heroku? 

Since IronMQ has a [beanstalkd interface](http://dev.iron.io/mq/reference/beanstalk) this should definitely be possible but would likely require a patch. Any pull request for IronMQ compatibility is welcome.