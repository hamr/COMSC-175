# COMSC-175 Introduction to Cloud Computing Discussions

## Discussion #6

### Prompt

We are nearing the end of the course.  In a reply to this message with at least 150 words, reflect on your learning experience.

* Think about two key takeaways that are the most meaningful to you. Why are these concepts significant to your understanding of cloud computing?
* What specific AWS concepts or topics have you found challenging, and why?
* How do you plan to use this knowledge moving forward?  Be specific about what "clicked" for you and any areas where you will apply the concepts in practice or future AWS-related projects.

### Response

> Think about two key takeaways that are the most meaningful to you. Why are these concepts significant to your understanding of cloud computing?

I’ve worked with on-premises systems, but this is the first time I’ve looked at cloud computing.  Two key takeaways for me are that cloud computing makes it possible to provision systems infrastructure in a way that is (1) programmable and (2) reproducible.

Programmability is significant because it is an efficiency multiplier that enables working with complex systems at scale.  The course understandably introduces AWS services through the browser interface, but some videos demonstrate the AWS command-line tool.  I can see how the CLI tool makes it possible to provision or destroy AWS services in scriptable ways.  Furthermore, having Lambda provision infrastructure or run arbitrary code dynamically in response to events like modifying an S3 bucket or DynamoDB opens additional possibilities.

Reproducibility is significant because it allows you to replicate production environments when testing application updates or reproduce bugs.  Since it’s easy to scale AWS infrastructure, you can even stress test an application or attempt to reproduce bugs that occur at scale without affecting the production environment, which is impossible with on-premises systems where test systems are always smaller than production systems.


> What specific AWS concepts or topics have you found challenging, and why?

One of biggest challenges with AWS for me is mapping all the marketing terms to technologies.  I appreciate the terminology that is descriptive, like “subnet,” “virtual private cloud,” or “EC2 instance type.”  But terms like “Aurora,” “Redshift,” and “Lightsail” are opaque and unhelpful.  A programmer might see this situation and refactor the names to make it obvious what the services do and how they are related, but I expect that will never happen.


> How do you plan to use this knowledge moving forward?  Be specific about what "clicked" for you and any areas where you will apply the concepts in practice or future AWS-related projects.

One of my responsibilities at my current job is provisioning and configuring on-premises systems.  The provisioning and configuration process is automated, but testing changes is done by hand.  I’m interested in using cloud infrastructure to create systems environments in which to test changes to verify that they have the expected results.  I now have enough knowledge to create a VPC, EC2 instances, and storage required to begin experimenting with this project.


## Discussion #5: Cloud Cloning

### Prompt

In this module we are seeing how storage works in AWS and how it relates to compute instances, databases, snapshots and disaster recovery.

Imagine the following scenario:

* Your company has a production database is running on an Amazon EC2 instance with an attached Amazon EBS volume.
* It's time for a major software update.  This could be some bug fixes or new features.  There is a high risk of something breaking.
* Downtime is not acceptable, and you need a way to test the update without affecting "live" customers.

Outline a strategy using the new material in this module that would enable a safe testing environment with the new software.  Your post should be at least 75 words long.

### Response

In order to test the update without downtime for the production system, we can create a test infrastructure that mirrors the production infrastructure.
EBS’s snapshotting and provisioning features make it easy to set up the database server in the test infrastructure with a volume created from a snapshot of the production database.
Then we can perform the update and run tests to verify that the system is functional.
If it turns out that the update process has adverse effects on the database, we’ll be in a position to recreate a volume from the snapshot and iterate on fixing the process.

To create the test infrastructure:

1. Create a snapshot of the volume used for database storage.
    * Create a tag to make it easy for a human to identify: `Name: db-snapshot`
    * Create another tag to indicate when the snapshot was taken: `Time: 2026-03-07T08:00:00Z`

    Note that we’ll keep this around in case we need to iterate on the update process.
    
    We may want to create more snapshots later to verify that changes to the production database don’t introduce problems for the upgrade process.

2. Create a new volume from the snapshot.
    * Create a tag to identify what the volume is for: `Name: db-volume`
    * Create a tag that references the snapshot time: `Snapshot: 2026-03-07T08:00:00Z`

3. Create a network for the test instances that mirrors the production network, including subnets, public and private IPs, security groups.

    Limit public exposure as much as possible with ingress rules in security groups.

4. Launch EC2 instances that mirror the production system’s instances.
    * Attach the database volume when launching the database instance.
    * Add a userdata script to add the filesystem to fstab and mount it at boot.

5. Perform the upgrade process, run tests, and iterate on fixes as necessary.


## Discussion #3: CloudFront

### Prompt

In this module we looked at Amazon CloudFront and how it can "position" content across a global network.  This is a somewhat different service than the others -- it assists in the delivery of content such as video, which requires more network bandwidth.  What problem is this trying to solve?  What is a scenario when you might decide to use it?

### Response

CloudFront is a service that provides a Content Delivery Network (CDN) that caches website content at network edges in order to reduce distance between users and website content.  The main purpose is to reduce the latency that users experience when accessing web content.

For example, for a user in San Francisco, the theoretical lower bound for receiving content from a server in London is about 29 milliseconds, whereas the lower bound is about 2 milliseconds for content cached at a network edge in Los Angeles (at the speed of light).

Caching content at network edges has a number of welcome side effects.  It provides a degree of regional load-balancing, which results in less load on the main servers and can help protect against malicious attacks like Distributed Denial of Service (DDOS) attacks.  It also provides a degree of redundancy:  if one CDN fails, another can be used.

You might decide to use CloudFront if you have a website that has geographically-diverse users in order to deliver web content in the fastest way possible.  It should be more advantageous as the size of the web content increases, such as streaming video content.


## Discussion #2: Your cloud strategy

### Prompt

> Imagine you are a business owner and are planning for the needs of your team and operations for the coming year.  Given a limited budget, what would be your approach for deciding how to use the cloud?
>
> List 2-3 factors that you would consider and explain why they would be important.   Alternatively, in your own experience at work or in school, have you been in a situation where you had to make a decision about using the cloud?   What was your approach and reasoning?

### Response

As a business owner planning for operational needs for the coming year, I would compare the total operational cost of on-premises infrastructure to the total cost of cloud-based infrastructure.
* Does one model or the other make more sense financially?
* Is it cheaper to run a subset of services locally and the rest in the cloud?

At the same time, I would look at how using on-premises or cloud-based infrastructure would affect developers or users. 
* How much work is required for developers to use on-prem vs cloud resources, or transition from one to the other?
* Would better availability help people work?
* Which workflows would benefit from a fixed set of resources and which would benefit from having compute resources on demand?
* What services might need to scale?



## Discussion 1: Introduction & Cloudy Thinking

### Discussion 1 Prompt

> Write a short post introducing yourself.  Let us know your preferred name and anything else you would like to share.

> To reflect on the first module, discuss one or more of these questions in your post:
* What is one reason you are interested in cloud computing?
* What is one way you imagine cloud computing could affecting a field or interest that matters to you?
* What is one question you hope to answer by taking this class?
* Describe any existing background or experience you have with cloud software, infrastructure, or a cloud-based application.

### Discussion 1 Response

Hi all, it’s great to see all these obviously talented and motivated people in the class!

My name is Robert Hamrick.  You can call me Robert or Rob -- either is fine.

I have almost no direct experience with engineering cloud-based applications or infrastructure (yet!).  I’ve worked in IT and systems engineering for a few years now, but only in environments that use on-premises infrastructure.  My current focus is on High Performance Computing.

I’m interested in adding basic cloud computing skills to my technical toolkit.  I’d like to use low-overhead cloud deployments to experiment with ideas for applications.  A longer term goal is to use cloud-based environments for testing changes to the system provisioning and configuration I do at work.
