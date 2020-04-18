### Install docker on an AWS EC2 instance

[Documentation from AWS](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/docker-basics.html)

Once the Docker service is installed, make sure to start it with:

sudo service docker start

Add ec2-user to the docker group, so that the user can execute Docker command without using sudo:

sudo usermod -a -G docker ec2-user