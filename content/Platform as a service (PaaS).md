This a model where fully managed platform is provided for hosting applications. The underlying infrastructure and also the software is managed for you.
- Built in scalability 
- Fine grained cost (you don't have to pay for unused resource)
- Built in automation
- Multi-tenant architecture
- Can cause vendor lock in
- Best for faster prototyping for startup solutions (services)
**Types of PaaS**: 
1. Fully managed such as google app engine, Heroku, Azure, Aws BeanStalk
2. Open platform PaaS such as Cloud Foundry, OpenShift, DotCloud PaaS (later Docker)
3. Data Processing as a service: AWS Elastic Map Reduce (EMR)
4. Function as a service: IBM function, Amazon Lambda, Google Cloud functions.
PaaS Deployments: Manual, Automatic from git and bitbuckt, Or from containers from container registries. 
Can be automated using CI/CD (like new image, re deploy Or new merge, or tag on git redeploy)

 PaaS Examples: Azure static web pages (JS and HTML, not database, or backend at all, it only runs on the users browser).
 Docker containers were first designed for DotCloud PaaS. 
 ![[Pasted image 20250601233043.png]]

Disadvantages of PaaS: Vendor lock in, No control on the underlying resources, like processor, Software and library versions etc, Available language limitation, more complex pricing model also you have to trust the vendor about the prices. 
  ![[Pasted image 20250601232953.png]]