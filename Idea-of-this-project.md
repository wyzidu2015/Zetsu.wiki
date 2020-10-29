
### 1. Background

It's a good idea to learn program language by writing a project. This is my first project of a series, "The After Work Program", which is used to try to develop something interesting and communicate with other programmer about how to write code well. 

In other words, I want to learn Golang in this project, including how to organize, write and test code in a program. I will try my best to finish this project and I also want to get your feedback about this project. It will be better you can complete this perfectly with me. 

The project is a distributed system to collect information between multi linux machines. There're three kinds of roles in the system, including "Server", "Monitor" and "Reporter". 
+ Server is used to collect, save and supply information of all Monitors. 
+ Monitors are used to collect information from linux machines. 
+ Reporter is used to export information to a report.

### 2. Name Origin
About the name, the main function of this project is like Zetsu(a character in Naruto). Zetsu is responsible for gathering information and he has many clones to finish work in a small cost. \
Just like this role, I hope this program can be as small as possible and won't take up too many memory and cpu resources.

### 3. Architecture
![Architecture](https://github.com/wyzidu2015/Zetsu/raw/main/wiki/images/architecture.png)

+ Server: a grpc server for uploading information
+ Monitor: a memory-resident process for regular collection
+ Reporter: a client for exporting report

### 4. Vision
It's hard to insist on an after-work program for me and I will try my best to keep moving. If you have the same trouble, we can monitor each other and work together to be better.

I hope this will be the beginning of my change.
