# How to install

Using currently node version 12.3.0

```
npm install
```

# How to run DEVELOPMENT MODE

On file save, it will refresh the application and start deploying the latest changes.

```
npm run dev
```

# How to build and run a LOCAL PRODUCTION mode application

This is what we do on the IUGA server. Production mode is different from development mode because all the files are static and load faster. It is optimized for production rather than development. This means things like variable names are more obfuscated for compression, etc.

```
npm run build
npm run productionstart
```