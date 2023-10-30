# MySQL

## Operation
- May need process management later. Works for now.

---

## ORM

### [Prisma](https://github.com/prisma/prisma)

#### Quick-start guide
> _**Note:**_ 
> - Very likely to be already done by Junsu. 
> - Request Junsu for `.env` credential file.

Assuming this is your first time Prisma init.

1. Install Prisma                            
`npm install -g prisma`
2. Add Prisma CLI as a development dependency to Node.js project (In root Node.js project directory).                   
`npm install prisma --save-dev`
3. Invoke Prisma CLI.   
`npx prisma`
4. Setup Prisma project by creating `Prisma schema` file.             
`npx prisma init`
5. Set the `DATABASE_URL` in the `.env` file to point to DB.             
`DATABASE_URL="mysql://{junsu}:{pw}@{domain}:{port}/{db_name}"`
6. Set the provider of the datasource rutiyblock in schema.prisma to match your database.         
```js
datasource db {
  provider = "mysql"
  url      = env("DATABASE_URL")
}
```
7. Configure Prisma schema (`backend/prisma/schema.prisma`).               
8. Migrate `schema.prisma` to our db                     
`npx prisma migrate dev --name init`               
> Or you can use `prisma db push`
               
> _**Note:**_                       
> Whenever you update your Prisma schema, you will have to update your database schema using either `prisma migrate dev` or `prisma db push`. This will keep your database schema in sync with your Prisma schema. The commands will also regenerate Prisma Client.

---

## Port
Running on port 3306.

---

## Connection string
Request Junsu.

---

## Note
- Use the user `dev`
    - Request Junsu for password
- **DO NOT COMMIT ANY CREDENTIALS**. Use `.env` or `.gitignore` with `db_connection.js.example` or your preferred method.
