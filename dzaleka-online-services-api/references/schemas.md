# Resource Schemas

## Services

```json
{
  "id": "string",
  "title": "string",
  "description": "string",
  "category": "string",
  "featured": true,
  "verified": true,
  "logo": "string (url)",
  "contact": {
    "email": "string",
    "phone": "string",
    "hours": "string"
  },
  "location": {
    "address": "string",
    "city": "string",
    "coordinates": {
      "lat": -13.7833,
      "lng": 33.9833
    }
  },
  "socialMedia": {
    "website": "string",
    "facebook": "string",
    ...
  },
  "lastUpdated": "ISO date",
  "status": "active"
}
```

## Events

```json
{
  "id": "string",
  "title": "string",
  "description": "string",
  "date": "ISO date",
  "time": "string",
  "location": "string",
  "organizer": "string",
  "category": "string",
  "image": "string (url)",
  "featured": boolean
}
```

## News

```json
{
  "id": "string",
  "title": "string",
  "description": "string (summary)",
  "content": "string (HTML/Markdown)",
  "publishedAt": "ISO date",
  "author": "string",
  "category": "string",
  "image": "string (url)",
  "featured": boolean
}
```

## Resources

```json
{
  "id": "string",
  "title": "string",
  "description": "string",
  "category": "string",
  "type": "doc | pdf | link",
  "url": "string",
  "featured": boolean
}
```

## Jobs

```json
{
  "id": "string",
  "title": "string",
  "organization": "string",
  "location": "string",
  "type": "full-time | part-time",
  "category": "string",
  "description": "string",
  "deadline": "ISO date",
  "posted": "ISO date",
  "status": "open | closed",
  "featured": boolean,
  "skills": ["string"],
  "contact": {
    "email": "string",
    "website": "string"
  }
}
```

## Photos

```json
{
  "id": "string",
  "title": "string",
  "description": "string",
  "image": "string (url)",
  "photographer": "string",
  "date": "ISO date",
  "tags": ["string"]
}
```

## Docs

```json
{
  "id": "string",
  "title": "string",
  "description": "string",
  "section": "string"
}
```
