# ## # Arctiq Quest For Success

Deploying an AWS Instance using Ansible
(Note: depending on you're Linux instance some dependencies will be required - Install when prompted)

1. Create a free AWS account (https://aws.amazon.com/console/), click sign-in to console at the top left of the page
2. On you linux machine Generate SSH Keys (this will be used to authenticate to AWS) - ssh-keygen or generate a Key through Amazon EC2 > Keypair > Create key (Add the created key to ~/.ssh
3. On you linux machine install ansible - sudo apt-get install ansible
4. create a directory on your desktop - mkdir <foldername>
5. Go into that directory - cd <foldername> 
6. In that folder create your inventory file and call it hosts - touch hosts
7. For this portion of the assignment create a host pointing to your local host 
   example:   [localhost] 
              localhost ansible_connection=local

8. Later on in the lab we will add [Webserver] to deploy an web application using ansible
9. Using the command line use ansible to ping your local host - ansible -i host -m ping localhost (if successful you should receive a pong in return)
10. Logon to the AWS console and under Services in the drop-down select IAM (We need to create a User)
11. Click on users and Add User 
12. Follow the steps to create a user (make sure programmatic is selected) - hit next 
13. For the purposes of this Lap give the user Administration privileges - click on Attach existing policies directly
14. Select AdministratorAccess 
15. Review and click on create
16. Here you need to download you Access Key ID and your Secret Key - click download csv (very important)
17. Now you need to add a Key Pair - this is how your yaml file will authenticate with AWS console 
18. In your AWS console click on Services - EC2
19. In the pane on the left scroll down and click on Key Pair 
20. Click on import Key Pair (this is where you will need your public ssh key that you created)
21. For this Lab name the Key Arctiq and paste your public key and click on import
22. On your linux box you will now need to create your .yml file - In your folder that you created on step 4 create a file with a .yml extention (ex. arctiq.yml)
23. Now we will create the yaml file
    example:
---

#This playbook will deploy an AWS EC2 Instance in the Ohio region. 

#Below will connect to localhost as per stated in the inventory file "hosts" where become is stating to run as sudo

 (-) name: Deploy EC2 Instance
  hosts: localhost
  become: true

#This is where we will use the ec2 module to spin up our instance. 
#Key_name: will be the same as the key name we created on the AWS console 
#instance_type:
#image:
#count: This will define how many instances to deploy 
#Region: This the region in your AWS console that you created your user under
#aws_access_key and aws_secret_key: This is the keys that are generated when you create a user, it is used to authenticate to AWS

  tasks:
    - ec2:
        key_name: Arctiq
        instance_type: t2.micro
        image: ami-4191b524
        wait: true
        count: 1
        region: us-east-2
        aws_access_key: AKIAI7Z7O2Y45RO5I4ZQ
        aws_secret_key: CiiGbUwWSDyDbgAjg4h+x3KanXwwIHKGVFuZXcEK

24. Save your yaml file
25. Its time to deploy your instance
26. On the command line in the directory you created run the following command - ansible-playbook -i hosts arctiq.yml 
Where -i is your inventory file and arctiq.yml is your yaml file. 
27. If successfull you should see the following out put
 
agurdial@ubuntu:~/Desktop/Arctiq$ ansible-playbook -i hosts arctiq.yml 

PLAY [Deploy EC2 Instance] *****************************************************

TASK [setup] *******************************************************************
ok: [localhost]

TASK [ec2] *********************************************************************
changed: [localhost]

PLAY RECAP *********************************************************************
localhost                  : ok=2    changed=1    unreachable=0    failed=0   

agurdial@ubuntu:~/Desktop/Arctiq$

28. To verify that you instance was create log back into your AWS console > Services > EC2 , in the pane on the left click on instances and you should see a newly spun instance.
 
In the next lab we will elaborate on the inventory file to deploy a web application using Ansible