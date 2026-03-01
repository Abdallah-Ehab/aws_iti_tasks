## aws task

# create vpc

![alt text](image.png)

![alt text](image-1.png)

![alt text](image-2.png)


# create public subnet

`
we borrow one bit so the subnet mask is
/25
`
`
ipv4 : 10.0.0.0/25
`

# create private subnet

`
since we borrowed one bit to make 2 subnets
`

`
ipv4 : 10.0.0.128/25
`

![alt text](image-3.png)



# subnets:

![alt text](image-4.png)

# create internet gateway
![alt text](image-5.png)


![alt text](image-6.png)


# attach to vpc
![alt text](image-9.png)

# create public routing table


![alt text](image-7.png)

![alt text](image-8.png)


![alt text](image-10.png)


# attach route table to public subnet:

![alt text](image-11.png)

# create private routing table

![alt text](image-12.png)


# create ec2

![alt text](image-13.png)


![alt text](image-14.png)

![alt text](image-15.png)


![alt text](image-16.png)

![alt text](image-17.png)

![alt text](image-20.png)

# edit security group inbound rules


![alt text](image-18.png)


# connect to the ec2 via ssh

![alt text](image-19.png)


![alt text](image-21.png)



![alt text](image-22.png)


![alt text](image-23.png)

![alt text](image-24.png)

















