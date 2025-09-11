# 📑 Schedule 관련 JSON Schema 모음

이 문서는 **Wego 프로젝트**에서 사용하는 여행 일정(JSON Schema) 정의들을 정리한 것입니다.  
각 스키마는 프로젝트 내 특정 목적에 맞게 분리되어 있으며, 모든 필드는 **필수(required)** 기준으로 작성되었습니다.

---

## 1) schedule_date.schema.json

일정 날짜 스키마
여행 시작일, 종료일만을 관리하는 최소 구조

<details> 
<summary>JSON Schema 보기</summary>

```json
{
  "type": "object",
  "properties": {
    "startDate": { "type": "string", "format": "YYYY-MM-DD" },
    "endDate": { "type": "string", "format": "YYYY-MM-DD" }
  }
}
```
</details>

## 2) schedule_time.schema.json

일차별 여행 시간 스키마
날짜별 시작/종료 시간을 관리

한 여행일자에 여러 시간대 배열을 가질 수 있음

<details> <summary>JSON Schema 보기</summary>

```json
{
  "type": "object",
  "properties": {
    "travelDayTimes": {
      "type": "array",
      "minItems": 1,
      "items": {
        "type": "object",
        "properties": {
          "date": { "type": "string", "format": "YYYY-MM-DD" },
          "startTime": { "type": "string", "pattern": "HH:MM" },
          "endTime": { "type": "string", "pattern": "HH:MM" }
        }
      }
    }
  }
}
```
</details>

## 3) schedule_places.schema.json

장소 리스트 스키마
선택된 여행 장소들의 contentId 배열 구조

<details> <summary>JSON Schema 보기</summary>

```json
{
  "type": "array",
  "minItems": 1,
  "items": {
    "type": "object",
    "properties": {
      "contentId": { "type": "string" }
    }
  }
}
```
</details>


## 4) schedule_route.schema.json

경로 포함 일정 데이터 스키마
임시 스키마에서 불필요한 속성 제거 후, 실제 경로 기반 일정 설계 구조

<details> <summary>JSON Schema 보기</summary>

```json
{
  "type": "object",
  "properties": {
    "slug": { "type": "string", "minLength": 1 },
    "start_date": { "type": "string", "format": "YYYY-MM-DD" },
    "end_date": { "type": "string", "format": "YYYY-MM-DD" },
    "days": {
      "type": "array",
      "minItems": 1,
      "items": {
        "type": "object",
        "properties": {
          "date": { "type": "string", "format": "YYYY-MM-DD" },
          "start_time": { "type": "string", "pattern": "HH:MM" },
          "end_time": { "type": "string", "pattern": "HH:MM" },
          "places": {
            "type": "array",
            "minItems": 1,
            "items": {
              "type": "object",
              "properties": {
                "content_id": { "type": "string" },
                "sequence": { "type": "integer", "minimum": 1 },
                "start_time": { "type": "string", "pattern": "HH:MM" },
                "end_time": { "type": "string", "pattern": "HH:MM" }
              }
            }
          },
          "accommodation": {
            "type": ["object", "null"],
            "properties": {
              "content_id": { "type": "string" },
              "sequence": { "type": "integer", "minimum": 1 },
              "start_time": { "type": "string", "pattern": "HH:MM" },
              "end_time": { "type": "string", "pattern": "HH:MM" }
            }
          }
        }
      }
    },
    "routes": {
      "type": "array",
      "minItems": 1,
      "items": {
        "type": "object",
        "properties": {
          "route_type": { "type": "string", "enum": ["car", "transit"] },
          "daily_route": {
            "type": "object",
            "patternProperties": {
              "YYYY-MM-DD$": {
                "type": "array",
                "minItems": 1,
                "items": {
                  "type": "object",
                  "properties": {
                    "sequence": { "type": "integer", "minimum": 1 },
                    "origin": { "type": "string" },
                    "destination": { "type": "string" },
                    "duration": { "type": "integer", "minimum": 1 }
                  }
                }
              }
            }
          }
        }
      }
    }
  }
}
```
</details>


## 5) `schedule_temp.schema.json`

**임시 일정 데이터 스키마**  
- 여행 일정 생성 중 임시 저장 구조  

<details>
<summary>JSON Schema 보기</summary>

```json
{
  "type": "object",
  "properties": {
    "slug": { "type": "string", "minLength": 1 },
    "start_date": { "type": "string", "format": "YYYY-MM-DD" },
    "end_date": { "type": "string", "format": "YYYY-MM-DD" },
    "days": {
      "type": "array",
      "minItems": 1,
      "items": {
        "type": "object",
        "properties": {
          "date": { "type": "string", "format": "YYYY-MM-DD" },
          "start_time": { "type": "string", "pattern": "HH:MM" },
          "end_time": { "type": "string", "pattern": "HH:MM" },
          "places": {
            "type": "array",
            "minItems": 1,
            "items": {
              "type": "object",
              "properties": {
                "content_id": { "type": "string" },
                "placeType": { "type": "string" },
                "title": { "type": "string" },
                "image": { "type": "string" },
                "sequence": { "type": "integer", "minimum": 1 },
                "start_time": { "type": "string", "pattern": "HH:MM" },
                "end_time": { "type": "string", "pattern": "HH:MM" }
              }
            }
          },
          "accommodation": {
            "type": ["object", "null"],
            "properties": {
              "content_id": { "type": "string" },
              "placeType": { "type": "string" },
              "title": { "type": "string" },
              "image": { "type": "string" },
              "sequence": { "type": "integer", "minimum": 1 },
              "start_time": { "type": "string", "pattern": "HH:MM" },
              "end_time": { "type": "string", "pattern": "HH:MM" }
            }
          }
        }
      }
    },
    "routes": {
      "type": "array",
      "minItems": 1,
      "items": {
        "type": "object",
        "properties": {
          "route_type": { "type": "string", "enum": ["car", "transit"] },
          "daily_route": {
            "type": "object",
            "patternProperties": {
              "YYYY-MM-DD$": {
                "type": "array",
                "minItems": 1,
                "items": {
                  "type": "object",
                  "properties": {
                    "sequence": { "type": "integer", "minimum": 1 },
                    "origin": { "type": "string" },
                    "destination": { "type": "string" },
                    "duration": { "type": "integer", "minimum": 1 }
                  }
                }
              }
            }
          }
        }
      }
    }
  }
}
```
</details>



## 6) `schedule_slug.schema.json`

**슬러그 스키마 (🔑 식별자 역할)**  
- 여행 일정의 고유 식별자(slug) 관리  
- 최소 1자 이상 문자열만 허용  

<details>
<summary>JSON Schema 보기</summary>

```json
{
  "type": "object",
  "properties": {
    "slug": { "type": "string", "minLength": 1 }
  }
}







