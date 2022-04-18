# Projects

## Base

```ts
interface ProjectBase {
	id: number;
	typeId: number;
	name: string;
}
```

## Projects Overview

```ts
interface ProjectOverview extends ProjectBase {
	totalConfigurations: number;
	totalEntries: number;
}
```

## Project Detail

```ts
interface ProjectDetails extends ProjectBase {
	totalEntries: number;
	configurations: ConfigurationOverview[];
}
```

## Responses
### Create
```ts
interface ProjectCreateResponse {
	id: number;
	typeId: number;
	name: string;
}
```
### Update
```ts
export interface ProjectUpdateResponse {
	id: number;
	typeId: number;
	name: string;
}
```
### Delete
```ts
export interface ProjectDeleteResponse {
	id: number;
	typeId: number;
	name: string;
}
```

# Configuration

## Base
```ts
interface ConfigurationBase {
	id: number;
	typeId: number;
	name: string;
}
```

## Config Overview

```ts
interface ConfigurationOverview extends ConfigurationBase {
	entries: number;
}
```

## Config Details

```ts
interface ConfigurationDetails extends ConfigurationBase {
	entries: ConfigurationEntry[];
}
```
```ts
interface ConfigurationEntry {
    id: number;
    key: string;
    value: string;
    disabled: boolean;
    expire: number;
}
```

Example of whole configuration data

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