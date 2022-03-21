# Projects

## Projects Overview


## Project Detail


# Configuration

## Config Overview

## Config Details

```ts
interface ConfigDetails {
    id: number;
    typeId: number;
    name: string;
    entries: ConfigDetailsEntry[];
}
```
```ts
interface ConfigDetailsEntry {
    id: number;
    key: string;
    value: string;
    disabled: boolean;
    expire: number;
}
```

Example

```json
{
  "id": 1,
  "name": "base",
  "typeId": 1,
  "entries": [
    {
      "id": 1,
      "key": "environment",
      "value": "dev"
    },
    {
      "id": 2,
      "key": "AUTH_REQUIRED",
      "value": true,
      "disabled": true,
      "expire": 6901232123
    },
    {
      "id": 3,
      "key": "sentry.secret",
      "value": "secretsecret"
    }
  ]
}
```