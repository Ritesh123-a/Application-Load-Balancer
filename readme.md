# AWS Application Load Balancer (ALB) with Multiple Target Groups:
## Project Overview
This project demonstrates the implementation of an AWS Application Load Balancer (ALB) using Path-Based Routing to distribute traffic to different target groups. Each target group serves a different application category (Home, Mobile, and Laptop) hosted on separate EC2 instances.

## Architecture Diagram
![](/img/Untitled%20Diagram.drawio%20(1).png)

## Objective
Configure an AWS Application Load Balancer to:

- Route /home requests to Home servers.
- Route /mobile requests to Mobile servers.
- Route /laptop requests to Laptop servers.
- Improve scalability and availability.

## AWS Services Used
- Amazon EC2
- Application Load Balancer (ALB)
- Target Groups
- Security Groups

## Deployment Steps
    Home-Server-1
    Home-Server-2
    Mobile-Server-1
    Mobile-Server-2
    Laptop-Server-1
    Laptop-Server-2
### 1.Create Home EC2 Instances using data-script:
Home -server
#### 1.1 Launch instance
![](/img/1%20(3).png)
#### 1.2 Add data-script in advance-section:
    Home
    #!/bin/bash
    sudo yum update -y
    sudo yum install -y httpd
    sudo systemctl start httpd
    sudo systemctl enable httpd
    echo "<h1>This is Home page $(hostname -f)</h1>" > /var/www/html/index.html
    
![](/img/2%20(2).png)
![](/img/3%20(3).png)

### 2.Create Mobile EC2 Instances using data-script:
    Mobile-server
    #!/bin/bash
    sudo yum update -y
    sudo yum install -y httpd
    sudo systemctl start httpd
    sudo systemctl enable httpd
    sudo mkdir /var/www/html/mobile
    echo "<h1>This is mobile page $(hostname -f)</h1>" >/var/www/html/mobile/index.html
#### 2.1 Launch instance
![](/img/4%20(3).png)
#### 2.2 Add data-script in advance-section:
![](/img/5-1.png)

### 3.Create Laptop EC2 Instances using data-script:
#### 3.1 Launch instance:
![](/img/7-1.png)
#### 3.2 Add data-script in advance-section:
    Laptop-server
    #!/bin/bash
    sudo yum update -y
    sudo yum install -y httpd
    sudo systemctl start httpd
    sudo systemctl enable httpd
    sudo mkdir /var/www/html/laptop
    echo "<h1>This is laptop page $(hostname -f)</h1>" >/var/www/html/laptop/index.html
![](/img/8-1.png)

- All launched instances:
- ![](/img/5%20(3).png)

### 4.Create Home target-group:
#### 4.1 Create target-group
![](/img/6%20(3).png)
#### 4.2 Give path for Health check:
![](/img/7%20(3).png)
#### 4.3 Select instances:
![](/img/8%20(3).png)
![](/img/9%20(3).png)
![](/img/10%20(3).png)
### 5.Create Laptop target-group:
#### 5.1 Create target-group
![](/img/11%20(3).png)
#### 5.2 Give path for Health check:
![](/img/12%20(3).png)
#### 5.3 Select instances:
![](/img/14%20(2).png)
![](/img/15%20(3).png)
![](/img/16%20(3).png)
### 6.Create Mobile target-group:
#### 6.1 Create target-group
![](/img/17%20(3).png)
#### 6.2 Give path for Health check:
![](/img/18%20(3).png)
#### 6.3 Select instances:
![](/img/19%20(3).png)
![](/img/20%20(2).png)

### 7.Create Application Load-Balancer:
#### 7.1 Select Application Load-Balancer:
![](/img/21%20(2).png)
#### 7.2 Give Name: 
![](/img/22%20(2).png)
#### 7.3 Select Availibality Zone:
![](/img/23%20(2).png)
#### 7.4 Select Security Group:
![](/img/24%20(2).png)
#### 7.5 Traffic Forward to Traffic:
![](/img/25%20(2).png)
#### 7.6 Add Listener rule:
![](/img/26%20(2).png)
![](/img/27%20(2).png)
#### 7.7 Add path condition:
![](/img/28.png)
#### 7.8 Set Priority for mobile rule:
![](/img/30%20(2).png)
#### 7.9 Add second rule for laptop
![](/img/31.png)
#### Add path condition:
![](/img/32.png)
#### Forward to target group:
![](/img/33.png)
#### Set Priority:
![](/img/34.png)

- Appilication Load balancer:
    ![](/img/36.png)
### 8.Access the application:
#### 8.1 Copied to end-point of A-LB:
![](/img/37.png)
#### 8.2 Output:

    This is Home page:
![](/img/38.png)

    This is Laptop page:
![](/img/39.png)
![](/img/40.png)

    This is Mobile page:
![](/img/41.png)
![](/img/42.png)