# Using Express/PostgreSQL/bcrypt to Store User Passwords

#### Let's start at the top!
- [ ] `npm init` (-y)
- [ ] `npm install pg express dotenv cors bcrypt`
- [ ] `npm install -D nodemon` (For ease of development)
- [ ] Create your `conn.js` to create `new Pool()`
- [ ] Create `server.js` file 
- [ ] Configure your `conn.js` to your liking

In the PostgreSQL Database, the password field can be text as the hashed password will be store here.

#### server.js

```
app.post("/", async (req, res) => {
   const { email, password } = req.body;
   try {
      const hashedPassword = await bcrypt.hash(password, #NUMBERofSalts);
      const newUser = await pool.query(
         "INSERT INTO table (email, password) VALUES ($1, $2)",
         [email, hashedPassword]
      );
      res.json("Account Created!");
   } catch {
      res.status(500).send();
   }
});

// CHECK TO SEE IF USER EXISTS AND COMPARES PASSWORD
app.post("/users/login", async (req, res) => {
   const { email, password } = req.body;

   const user = await pool.query("SELECT email, password FROM table WHERE email = $1", [email]);
   if (user.rows[0] === undefined) {
      res.status(400).json("User Not Found");
   }

   try {
      if (await bcrypt.compare(password, user.rows[0].password)) {
         res.json(user.rows[0].user_id);
      } else {
         res.json("Wrong Password");
      }
   } catch {
      res.status(500).send();
   }
});
```


- https://heynode.com/blog/2020-04/salt-and-hash-passwords-bcrypt/
- https://github.com/kelektiv/node.bcrypt.js