This platform is part of one of IMAJ’s (Institut Mondial d’Art de la Jeunesse) projects. Its aim is to promote the recognition of childhood and youth and to work for its inclusion in the memory of humanity, from educational, cultural and scientific activities organized in the international ideal of UNESCO. Therefore, it is important to them to make a project that will impact in the most positive way future generations. Thus, we must be away of the environmental impacts of this project. 
Here below are the dispositions that have been taken.

# The advantages of serverless 

If we analyse the environmental impact of digital infrastructure, we observe that the majority of the greenhouse gas emissions is due to server calculations and stockage:
 
![](https://scontent.fsxb1-1.fna.fbcdn.net/v/t1.15752-9/286183112_1181376085970448_8571422112265049960_n.jpg?_nc_cat=111&ccb=1-7&_nc_sid=ae9488&_nc_ohc=Mxj-uoiGsKcAX8s2owV&_nc_ht=scontent.fsxb1-1.fna&oh=03_AVKjEzAK1S46h1FWYIxIA5w2XrjjiaFuhmDGimqrko1zzg&oe=62C70C86)

_Source : https://hal.archives-ouvertes.fr/hal-03009741v2_

It is to be noted that more than half of the impact is due to the use of the servers and not their production. So, it is interesting to find a way to lower the environmental impact of our system by focusing on the operations of the servers. 

Therefore, we are interested in using a serverless system. It is a cloud development model that enables developers to concentrate only on the code and not on the server management of a project. Indeed, there are still servers in this model, but they are abstracted from the app development: the provider oversees maintaining and scaling the server infrastructure. That is to say that all the servers are mutualised and function for several other projects, in comparison to running your own server. In its 2021 report, HAL Open science advises to mutualise all the infrastructure. Thus, we will implement a serverless model.

However, it would be interesting to compare this model with another one to make sure of this information. To do so, we shall assume that the cost of the platform is proportional to its environmental impact. Indeed, our provider (AWS) does not provide a carbon footprint of its services, so we must make assumptions.

_Source : https://www.ibm.com/cloud/learn/serverless, https://www.redhat.com/en/topics/cloud-native-apps/what-is-serverless, https://hal.archives-ouvertes.fr/hal-03009741v2_

# Storage class 

In our project, we changed the storage classes to adapt their environmental impacts to the usage that we have of them and not only use the default settings. This will enable to intelligently distribute resources. Indeed, the impact of digital objects depend on the number of copies that exist, the time it takes to retrieve them, their size and how many times we access them. 

We have 2 types of data: 
* Data that are crucial because we do not want to lose them, but that we do not access frequently: it would be nearly impossible to retrieve them, but we do not care if it takes a lot of time to download them.
* Data that we want to access e we use them on a daily basis and that we can regenerate. We would not care if we lost them. 

In our project, the first type represents the original image of the picture. Indeed, not a lot of people want to look at the picture with all the details. They are satisfied with the optimised version of it. However, if lost, we cannot retrieve it easily. We would have to rescan the drawing. 

Therefore, we chose the storage class **S3 Standard-IA** that corresponds to the frequency and importance of the object that we want to store.

Concerning the second type, we chose the storage class **RRS** because it is for noncritical, frequently accessed data. If lost, we can regenerate them with lambda functions.

_Source: https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-class-intro.html_