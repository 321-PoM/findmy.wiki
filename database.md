# MySQL

## Operation
- May need process management later. Works for now.

## ORM

### [Prisma](https://github.com/prisma/prisma)

#### Quick-start guide
> _**Note:**_ 
> - Very likely to be already done by Junsu. 
> - Request Junsu for `.env` credential file.

Assuming this is your first time Prisma init.

1. Add Prisma CLI as a development dependency to Node.js project (In root Node.js project directory).
`npm install prisma --save-dev`
2. Invoke Prisma CLI.
`npx prisma`
3. Setup Prisma project by creating `Prisma schema` file.
`npx prisma init`
4. Set the `DATABASE_URL` in the `.env` file to point to DB. 
`DATABASE_URL="mysql://{junsu}:{pw}@{domain}:{port}/{db_name}"`
5. Set the provider of the datasource block in schema.prisma to match your database.
```js
datasource db {
  provider = "mysql"
  url      = env("DATABASE_URL")
}
```
3. Run prisma db pull to turn your database schema into a Prisma schema.
4. Run prisma generate to generate the Prisma Client. You can then start querying your database.
  

## Port
Running on port 3306.

## Connection string
Request Junsu.

## Note
- Use the user `dev`
    - Request Junsu for password
- **DO NOT COMMIT ANY CREDENTIALS**. Use `.env` or `.gitignore` with `db_connection.js.example` or your preferred method.
