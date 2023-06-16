I faced the error requested access to the resource is denied while I was trying to push my [docker](https://www.docker.com/) image of spring boot application to [Docker Hub](https://hub.docker.com/) but unfortunately when I issued the docker push command I immediately got the error.

In this article, we will look at How to fix the requested access to the resource denied error and also the recommended ways to use the docker push command so that you can avoid this type of error in the future.

(Note: - If you are in a real hurry then you can directly jump to [Step 4](https://jhooq.com/requested-access-to-resource-is-denied/#4-step-3---docker-login-before-pushing-the-docker-image-to-docker-hub) and [Step 5](https://jhooq.com/requested-access-to-resource-is-denied/#4-step-3---docker-login-before-pushing-the-docker-image-to-docker-hub) but I would highly recommend you to go through this blog post to fix the issue properly)

Here are the steps which you need to follow for troubleshooting -

1) docker logout -

2) Docker build and tag
   docker build -t cy2023.

3) Docker tag as per the docker hub repository name
   docker tag cy2023 harsh595/cyprus-int-2023
   # docker tag <image_name> username/<repository_name>

4) docker login 

5) docker push harsh595/cyprus-int-2023
   # docker push username/<repository_name>

Voila, your error is gone.

Reference> https://jhooq.com/requested-access-to-resource-is-denied/