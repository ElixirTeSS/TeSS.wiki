1. Make changes to the Swagger: https://app.swaggerhub.com/apis/fbacall/TeSS-JSON-API/0.2.0#

2. On SwaggerHub: Check the codegen options for "Client > Javascript":
```
useES6: false
projectName: tess_json_api
moduleName: TessJsonApi
```
3. On Github: Clone the JSON-API client repo: https://github.com/ElixirTeSS/tess-json-api-client

3. On SwaggerHub: Download a "Client > Javascript" ZIP, and extract to the directory where the above repo was cloned, replacing any files that conflict.

4. In JSON-API client repo directory: Commit and push changes to client repo.

5. On SwaggerHub: Download JSON (Unresolved)

6. In TeSS directory: Copy the above JSON into public/json-api-swagger.json and commit & push