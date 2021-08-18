We need to detail a list of issues that people have using the Imperial HPC so they we can get them resolved. Please list/describe any issues that you have below.

# HPC handles NextFlow badly
## running the HelloWorld tutorial takes 30 mins to queue sometimes
## you cannot queue more than 50 jobs at a time which is absurd)
See some related notes here: [[NextFlow]]
Normally, on the HPC you can run job arrays, which allow you to run up to 10,000 jobs at a time. Essentially these are all put into the queue at the same time and whenever space becomes available for the job parameters you have specified then these jobs run. You can't do this with Nextflow, however, I believe this is a Nextflow limitation and not HPC. 
## NextFlow pipelines that uses java based application such as picard fails with java sigbus error.

# RStudio server cannot be launched with user-specified amounts of RAM
Chris Cave-Ayland (RCS team) noted: 
- "There is one upcoming project that may lay the ground work for users to deploy their own RStudio sessions within jobs but hard to say if/when that may come to fruition."
- "Well a planned configuration change in the near future should make the 256gb doable in batch (without having to resort to the large memory queue)"

# RStudio server can become heavily laggy
I'd previously asked if it would be possible to launch new RStudio instances on dedicated nodes. They said they had an idea for how this could be done, but they couldn't spend any time implementing this anytime soon.

# The login nodes can be laggy
It generally takes a long time to queue for jobs (but this can be overcome by paying for priority). Not really, I've used express queue but with large-mem jobs the waiting time for even express queue can be quite long and at times hold for 3 days. 

# Large-mem jobs (with cpu multiple of 10 and memory mulitple of 120) which are sent to ax4 frequently fail due to exceeding cpu quota.
A recent meeting with Santiago revealed that ax4 is going to retire really soon and some newer machines will replace the large-mem job but I have my doubts. 