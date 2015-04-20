[Continuous sidekiq job integration reference](http://stackoverflow.com/questions/17812784/how-can-i-run-a-continuous-background-job-with-sidekiq)

**Sidekiq Start Command : **
        bundle exec sidekiq
**Continuous integration on config/initializers folder :** 
        Thread.new do 
          while true  
          ParamsFilterModule.perform_async()  
          sleep 1 
        end
        end