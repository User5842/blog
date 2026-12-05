# API Design

## User Stories

- [] Return a list of articles
- [] Return a single article
- [] Create a new article
- [] Delete a single article
- [] Update a single article
- [] Filter a collection of articles using the published date or tags

## Entities

### Author

Id: int
Name: string

### Post

Author: Author
AuthorId: int
Content: string
Description: string?
Id: int
PublishedDate: DateOnly?
Tags: ICollection<Tag>
Title: string

### Tag

Id: int
Name: string

## Entity Diagram

```mermaid
classDiagram
    direction LR

    class Author {
        int Id
        string Name
    }

    class Post {
        int Id
        string Title
        string? Description
        string Content
        int AuthorId
        DateOnly? PublishedDate
    }

    class Tag {
        int Id
        string Name
    }

    Author "1" -- "0..*" Post : writes
    Post "0..*" -- "0..*" Tag : has tags
```

## Endpoints

### GET Articles

```http
GET /todos HTTP/1.1
Accept: application/json
Host: localhost:5032
```

```http
HTTP/1.1 200 OK
Content-Type: application/json
```

```json
[{}]
```
