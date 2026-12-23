# Deploying API Platform Applications

API Platform apps are super easy to deploy in production thanks to the
[Docker Compose definition](docker-compose.md) and to the [Kubernetes chart](kubernetes.md) we
provide.

We strongly recommend using Kubernetes or Docker Compose to deploy your apps.

If you want to play with a local Kubernetes cluster, read
[how to deploy an API Platform project on Minikube](minikube.md).

If you don't want to use Docker, keep in mind that the server application of API Platform is a
standard Symfony project, while the Progressive Web Application is a standard Next.js project:

<p align="center" class="symfonycasts"><a href="https://symfonycasts.com/screencast/ansistrano?cid=apip"><img src="../symfony/images/symfonycasts-player.png" alt="JWT screencast"><br>Watch the Animated Deployment with Ansistrano screencast</a></p>

- [Deploying the Symfony application](https://symfony.com/doc/current/deployment.html)
- [Deploying the Next.js application](https://nextjs.org/docs/deployment)

Alternatively, you may want to deploy API Platform on a PaaS (Platform as a Service):

- [Deploying the server application of API Platform on Heroku](heroku.md)
- [Deploying API Platform on Platform.sh (outdated)](https://platform.sh/blog/deploy-api-platform-on-platformsh)

## Distributing Applications Without the Source Code

If your customers run your API on their own servers, you can ship it without its source code by
encrypting it with [CaraPHPace](https://caraphpace.dev), a commercial PHP encoder made by Kévin
Dunglas (the creator of API Platform and FrankenPHP, and a Symfony Core Team member). Encrypted
files run with the CaraPHPace loader and the license key you issue to each customer.

The Docker setup that the installer scaffolds with `--with-docker` comes from Symfony Docker: follow
[the Symfony Docker guide](https://github.com/dunglas/symfony-docker/blob/main/docs/source-protection.md)
in your project to encrypt the API in the production image. For other setups, read the CaraPHPace
guides for [Symfony](https://caraphpace.dev/docs/symfony) and
[Laravel](https://caraphpace.dev/docs/laravel).
