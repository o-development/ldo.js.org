# Function: guaranteeFetch

▸ **guaranteeFetch**(`fetchInput?`): typeof `fetch`

Guantees that some kind of fetch is available

#### Parameters

| Name          | Type                                                                                                                                                                             | Description                                                       |
| :------------ | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :---------------------------------------------------------------- |
| `fetchInput?` | (`input`: `RequestInfo` \| `URL`, `init?`: `RequestInit`) => `Promise`\<`Response`\>(`input`: `string` \| `Request` \| `URL`, `init?`: `RequestInit`) => `Promise`\<`Response`\> | [MDN Reference](https://developer.mozilla.org/docs/Web/API/fetch) |

#### Returns

a proper [`fetch`](https://developer.mozilla.org/docs/Web/API/fetch) object.

#### Defined in

[packages/connected-solid/src/util/guaranteeFetch.ts:10](https://github.com/o-development/ldo/blob/db87958cb6f858f6cf7340ba5d9536a3a794d587/packages/connected-solid/src/util/guaranteeFetch.ts#L10)
