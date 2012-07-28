## Introduction

This is a guide towards how to use Backburner in production. In real applications, you will likely have all sorts of jobs, some of which are more important then others and some that require special queues to keep them separated from the other tasks.

By default, every job class in Backburner has a custom queue named after the class. For instance, a `NewsletterSender` would have a tube called "newsletter-sender". This can all be changed easily, but Backburner provides sensible defaults. 

Next, let's imagine a sample application and how this uses Backburner in order to demonstrate practical usage. 

## SampleBlog

Let's suppose we have an application called __SampleBlog__ which is a very simple blog with certain background tasks. The tasks that need to be backgrounded are as follows:
 
 * Fetching connected facebook information for a user
 * Sending a new user welcome after signup
 * Sending a reset password email after signup
 * Blog post cache pre-warming when a new post is created

These four tasks are the first things needed to be backgrounded. Let's suppose we already have a `UserMailer` object setup which sends these emails:

```ruby
class UserMailer
  def self.deliver_user_welcome(user_id)
    # ...send email to user_id...
  end

  def self.deliver_reset_password(user_id)
    # ...send reset password email to user_id...
  end
end
```

We also have a `User` model that sends the appropriate emails using the `UserMailer`:

```ruby
class User
  after_create :deliver_welcome_email

  protected

  def reset_password!
    # ...reset password
    UserMailer.deliver_reset_password(user_id)
  end

  def deliver_welcome_email
    UserMailer.deliver_user_welcome(self.id)
  end
end
```

We also have a method we wrote that fetches a user's facebook account information:

```ruby
class User
  def fetch_fb_data
    facebook = FacebookFakeClient.new(self.access_token)
    fb_user = facebook.get(:user) # Sends a fb api request
    update_attributes(:avatar => fb_user.profile_picture, :location => fb_user.location)
  end
end
```

And we currently have no way to pre-warm the cache for a post in our application. Ok, now we want to add Backburner and background process these jobs!

## Let's Backburn

Setting up Backburner is pretty straightforward. First, let's install beanstalkd:

```bash
$ apt-get install beanstalkd
```
Next, add to the Gemfile:

```ruby
# Gemfile

gem 'backburner', '~> 0.0.3'
```

and then run `bundle` and you are setup. Next, let's configure our backburner settings:

```ruby
# app.rb

Backburner.configure do |config|
  config.beanstalk_url = "beanstalk://127.0.0.1"
  config.tube_namespace = "sampleblog.jobs"
  config.on_error = lambda { |e| Airbrake.notify(e) }
end
```

Here we have setup beanstalk to a local instance and setup a prefix for all backburner tubes. The prefix ensures no tube name collisions with other apps using beanstalkd. We also have every job error reporting to airbrake so we can track jobs that failed and why.

## Backgrounding Tasks