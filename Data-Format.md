## Chrome Extension

```json
{
    user: user,
    tabId: tabId,
    title: tab.title,
    url: tab.url,
    visitedTime: new Date().getTime()
}
```

## Kafka

### Topic

- `stackOverflow`
- `github`
- `others`

### Payload Format

```
val user: String,
val keyword: String,
val url: String,
@DateTimeFormat(pattern = "yyyy-MM-dd'T'HH:mm:ss")
val visitedTime: LocalDateTime,
val siteDomain: SiteDomain
```

---

## Opensearch Index Format

```
- user
- url
- visitedTime
- searchKeyword
- siteDomain
- GUID (counter)
```

---

## ~~MySQL~~

### resolved keyword

resolved된 키워드를 저장하기 위한 테이블

```
- id
- user
- keyword
- GUID
```

### solution URL

resolved keyword의 solution url을 저장하기 위한 테이블

```
- id
- URL
- fid (resolved keyword's `id`)
```
