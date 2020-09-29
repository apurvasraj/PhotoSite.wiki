**Solution for Issue 1:** “what happens when an instance stops running?"
When an instance stops, there is a loss of data where we have to create instances again. To prevent re-setup, We can create the image and can be viewed under AMI.

![](https://user-images.githubusercontent.com/71725293/94476760-bee6b180-0185-11eb-8d08-57021fb206a4.png)


![](https://user-images.githubusercontent.com/71725293/94479247-5e597380-0189-11eb-95c5-8e9996f8ffa3.png)

![](https://user-images.githubusercontent.com/71725293/94522708-eb7de600-01e4-11eb-8367-ad25f1f0313a.png)

![](https://user-images.githubusercontent.com/71725293/94522676-dc973380-01e4-11eb-91ac-01e9d96fa4e0.png)


![](https://user-images.githubusercontent.com/71725293/94522646-d0ab7180-01e4-11eb-8f12-14e4839715b6.png)

Next We can use the AWS Command Line Interface (AWS CLI) to run a VM Import/Export job. Then, a copy of server is created as an Amazon Machine Image (AMI) and uploaded to an Amazon Simple Storage Service (Amazon S3) bucket. You can launch the AMI as an EC2 instance.Before importing a VM, we need to prepare your AWS environment by creating a service account with appropriate permissions, and must prepare our locally hosted VM so that it will be accessible once it is imported into AWS.Install the AWS CLI on an on-premises client and configure it with the AWS credentials generated for the VM import user.

Create a new S3 bucket in the same AWS Region of EC2 instance and create an IAM role with trust-policy.json. Replace disk-image-file-bucket with your S3 bucket name. Then Upload the image to the S3 bucket. Now run the AWS CLI command import-image. Finally the image will be imported as an AMI, then we should launch the instance from an AMI with choosing instance type and configuring it.





**Solution for Issue 2:** what happens when you reboot an instance and what can you do?"

When we reboot an instance, the IP address changes. So create an Elastic IP.

Step 1: Click on Elastic IPs
![](https://user-images.githubusercontent.com/71725293/94477493-d6726a00-0186-11eb-8441-32ea64f29545.png)


Step 2:
![](https://user-images.githubusercontent.com/71725293/94477496-d70b0080-0186-11eb-95f0-a23a863afba8.png)


Step 3:
![](https://user-images.githubusercontent.com/71725293/94477498-d7a39700-0186-11eb-9be8-278fc2037f7e.png)


Step 4:
![](https://user-images.githubusercontent.com/71725293/94477485-d3777980-0186-11eb-8d8f-eedd537bac58.png)

