1. Restart your development server:
   ```sh
   npm run dev
   ```
2. Open your GraphQL Playground:
   👉 **http://localhost:3000/api/graphql**
3. Run this query to test:
   ```graphql
   query {
     ads {
       id
       platform
       headline
       description
     }
   }
   ```

This should now work without errors! Let me know if you run into any other issues. 🚀🔥