<p align="center">
  <a href="http://nestjs.com/" target="blank"><img src="https://nestjs.com/img/logo-small.svg" width="120" alt="Nest Logo" /></a>
</p>

<p align="center">
A package which supplements <a href="https://nestjs.com/">NestJS</a> applications with out of the box CRUD functionality and parameter actions.
</p>
<p align="center">
  <a href="https://www.npmjs.com/package/nest-utilities"><img src="https://img.shields.io/npm/dt/nest-utilities.svg" alt="NPM Downloads" /></a>
  <a href="https://www.npmjs.com/package/nest-utilities"><img src="https://img.shields.io/npm/v/nest-utilities.svg" alt="NPM Version" /></a>
</p>

## Getting started
First install the package.
```bash
$ npm install nest-utilities
```

Then initialize the package using your NestJS application in your main.ts.

```Typescript
async function bootstrap() {
  const app = await NestFactory.create(AppModule);

  initNestUtilities(app);

  await app.listen(process.env.PORT);
}

```

And you're good to go! You can start creating [services](https://github.com/MartinDrost/nest-utilities/wiki/Service-abstract) and [controllers](https://github.com/MartinDrost/nest-utilities/wiki/Controller-abstract) while keeping your application DRY and focusing on features.