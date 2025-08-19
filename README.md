# GraphQL Movie Database API

## Implementation Type

GraphQL API implementation for the Movie Database assignment.

## Links

- GraphQL Playground: http://localhost:3000/graphql (when running locally)
- https://cscloud7-113.lnu.se/api/graphql (production)

## Description

A GraphQL API that provides access to a movie database, allowing users to:

- View movies, actors, and ratings
- Perform CRUD operations on movies (with authentication)
- Search and filter movies
- View actor information and their associated movies
- Access movie ratings

## Technologies Used

- Node.js
- Express
- Apollo Server
- MongoDB
- JWT for authentication
- Jest for testing
- Newman/Postman for API testing

## Installation Instructions

### Prerequisites

- Node.js (v14 or higher)
- MongoDB
- npm or yarn

### Setup Steps

1. **Clone the Repository**

   ```bash
   git clone [repo-url]
   cd [repo-name]
   ```

2. **Install Dependencies**

   ```bash
   npm install
   ```

3. **Environment Setup**
   Create a `.env` file in the root directory:

   ```env
   PORT=4000
   MONGODB_URI=your_mongodb_uri
   JWT_SECRET=your_jwt_secret
   ```

4. **Run the Seed Script**

   ```bash
   npm run seed
   ```

5. **Start the Server**
   ```bash
   npm start
   ```

## API Testing

### Using Postman

1. **Import the Collection**

   - Download `MovieDatabase GraphQL API Tests.postman_collection.json` from this repository
   - Open Postman
   - Click "Import" and select the downloaded file

2. **Set Up Environment**

   - Import `example.postman_environment.json`
   - Create a new environment based on the example
   - Fill in required variables:
     - `baseUrl`: Your API URL
     - `authToken`: Will be automatically set after login

3. **Run Tests**

   ```bash
   # Install Newman (if running via CLI)
   npm install -g newman

   # Run the collection
   newman run MovieDatabase GraphQL API Tests.postman_collection.json -e your_environment.json
   ```

### Using GraphQL Playground

The GraphQL Playground is available at `http://localhost:4000/graphql` when running the application in development mode.

#### Example Queries

```graphql
# Fetch all movies
query {
  movies {
    id
    title
    release_year
    genre
    description
  }
}

# Fetch movie ratings
query {
  ratings(movie_id: "15602") {
    id
    text
    movie {
      title
    }
  }
}
```

#### Example Mutations

```graphql
# Register a new user
mutation {
  register(input: { username: "testuser", password: "password123" }) {
    token
    user {
      id
      username
    }
  }
}
```

#### Authentication in Playground

To test authenticated mutations:

1. Run the login mutation to get a token
2. Click "HTTP HEADERS" at the bottom
3. Add:

```json
{
  "Authorization": "Bearer your_token_here"
}
```

## API Features

### Queries

- `movies`: Fetch all movies with optional filtering
- `movie(id)`: Fetch a specific movie
- `actors`: Fetch all actors
- `ratings(movie_id)`: Fetch ratings for a specific movie

### Mutations

- `register`: Create a new user account
- `login`: Authenticate and receive JWT token
- `addMovie`: Add a new movie (requires auth)
- `updateMovie`: Update existing movie (requires auth)
- `deleteMovie`: Delete a movie (requires auth)

## Error Handling

The API implements comprehensive error handling for:

- Authentication failures
- Invalid input data
- Missing resources
- Server errors

## Development

```bash
# Run in development mode
npm run dev

# Run tests
npm test
```

## API Documentation

The API documentation is available in two formats:

1. **GraphQL Playground**: [https://cscloud7-113.lnu.se/api/graphql](https://cscloud7-113.lnu.se/api/graphql)
   - Interactive API Explorer
   - Complete Schema Documentation
   - Real-time Query Testing

2. **Swagger Documentation**: [https://cscloud7-113.lnu.se/api/api-docs](https://cscloud7-113.lnu.se/api/api-docs)
   - OpenAPI 3.0 Specification
   - REST-style Documentation
   - Authentication Details
   - Request/Response Examples

### Authentication
For protected mutations, include the JWT token in the Authorization header:
```json
{
  "Authorization": "Bearer your_token_here"
}
```

### Common Operations

#### Query Movies
```graphql
query {
  movies {
    id
    title
    release_year
    genre
    description
  }
}
```

#### Get Single Movie
```graphql
query {
  movie(id: "15602") {
    title
    release_year
    genre
  }
}
```

#### Register New User
```graphql
mutation Register($input: RegisterInput!) {
  register(input: $input) {
    token
    user {
      id
      username
    }
  }
}

# Variables:
{
  "input": {
    "username": "testuser",
    "password": "password123"
  }
}
```

### Error Handling
The API returns structured errors:
```json
{
  "errors": [
    {
      "message": "Error description",
      "extensions": {
        "code": "ERROR_CODE"
      }
    }
  ]
}
```

## Contributing

Engla Sundström (es226if@student.lnu.se)
