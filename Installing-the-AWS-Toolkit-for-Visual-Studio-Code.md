You will find below a PDF extracted from the [AWS documentation](https://docs.aws.amazon.com/toolkit-for-vscode/latest/userguide/setup-toolkit.html) that shows how to install the AWS Toolkit for Visual Studio Code.

Here it is : [aws-tookit-vscode-ug.pdf](https://github.com/Hypertopic/Steatite/files/8876842/aws-tookit-vscode-ug.pdf)

We will follow the different parts of the doc and mark up what is more important linked to Steatite v7. 

_Each part of the bullet list will be formed like this "**Number of the page • Part of the document**", for exemple "**Page 2 • Optional**"_

- **Page 2 • Optional** : In our case, you can download the _Node.js SDK_ because we use Node.js in our project.
- **Page 2 • Optional** : We also downloaded the _AWS SAM CLI_ in order to "_develop, test, and analyze_" our serverless application locally. With this feature, you can execute commands in the terminal in order for exemple to upload a function modified locally on AWS Lambda that is distant.  
- **Page 3 • Optional** : We used the _npm_ package manager to work with Node.js.
- **Page 3 • Install the Toolkit for VS Code** : Here is what you should see when you type "AWS Toolkit" in the search bar in the extensions submenu.

![Logo of the AWS Toolkit extension in VS Code extensions search bar](https://user-images.githubusercontent.com/45626870/173020134-ce333e00-772a-4b60-86ea-8c4ac60ba2a3.png)

- **Page 4 • Establishing credentials for the AWS Toolkit for Visual Studio Code** : Just follow the tutorial that explain clearly what you have to do.
- **Page 9 • Connecting to AWS through the AWS Toolkit for Visual Studio Code** : Same as the part before.
- **Page 13 • Add a Region to the AWS Explorer** : In this case, we selected the region _**eu-west-3**_

![Region eu-west-3 found after searching in the AWS region search bar in VS Code](https://user-images.githubusercontent.com/45626870/173026157-a1467b94-429f-4d6d-9200-32b62bcff776.png)

Here is the result on the AWS menu :

![All features attached to the account used in AWS and the region used (here eu-west-3)](https://user-images.githubusercontent.com/45626870/173026535-4c1cbd77-b5c4-44d8-b1a4-6042a358cc8b.png)

> Eveything is configured now ! You can go through the different topics of the documentation we used in order to work with different features such as Lambda.

