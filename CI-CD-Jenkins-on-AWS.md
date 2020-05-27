1. Start Jenkins instance and install AWS CLI and configure it (also for Jenkins user)
* Install Java
* Install maven
* Install git
* Configure path variables
2. Start test runner instance and install Selenoid. Configure SSH and 4444 (wd/hub) port for Jenkins access
* Install docker
* Install selenoid
3. Configure Jenkins jobs to start and stop test runner instance:
* Set project link (for example on github) and credentials
* To start instance:
```bash
aws ec2 start-instances --instance-ids <ID>
aws ec2 wait instance-running --instance-ids <ID>
```
* To stop instance:
```bash
aws ec2 stop-instances --instance-ids <ID>
aws ec2 wait instance-stopped --instance-ids <ID>
```
* To avoid paying for static IP for test runner - need another bash code to extract public IP and pass to test run, eg:
```bash
runnerIp=$(aws ec2 describe-instances --instance-ids i-04f53ab2cb6058943 --query "Reservations[*].Instances[*].[PublicIpAddress]")
mvn clean test -Dselenide.browser=firefox -Dremote.selenium=true -Dremote.baseUrl=http://$runnerIp:4444/wd/hub
```
* Configure Allure reports