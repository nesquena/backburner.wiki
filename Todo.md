List of tasks to complete or investigate adding to backburner:

* Custom front-end in sinatra for viewing backburner jobs
  * Refer to https://github.com/denniskuczynski/beanstalkd_view
* Control retries at the job level
  * `max_job_retries 0` - Set at the job object class level (along with `queue`)