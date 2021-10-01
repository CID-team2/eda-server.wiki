REST API 목록
=================
[수정] SwaggerHub 추가  
 [https://app.swaggerhub.com/apis/rorhcdream/EDA/0.0.1#](https://app.swaggerhub.com/apis/rorhcdream/EDA/0.0.1#) 

# 1. REST API란?
다음 링크의 글을 읽어보자. 정리는 나중에 할 것이다.
[링크](https://gmlwjd9405.github.io/2018/09/21/rest-and-restful.html)

## 1.1. REST 특징
### 1.1.1. 서버-클라이언트
### 1.1.2. 무상태
### 1.1.3. 캐시처리가능
### 1.1.4. 계층화
### 1.1.5. Code-On-Demand
### 1.1.6. 인터페이스 일관성

## 1.2. REST API 설계 기본 규칙
(출처: https://gmlwjd9405.github.io/2018/09/21/rest-and-restful.html)   
참고: 리소스 원형 분류
>* 다큐먼트: 객체 인스턴스나 DB 레코드와 유사한 개념
>* 컬렉션: 서버에서 관리하는 디렉터리라는 리소스
>* 스토어: 클라이언트에서 관리하는 리소스 저장소

1. 리소스는 동사보다는 명사를, 대문자보다는 소문자를 사용한다.
2. 다큐먼트 이름으로는 단수명사를, 컬렉션과 스토어의 이름으로는 복수명사를 사용한다.
3. 행위는 HTTP Method로 표현하고, URI에 행위에 대한 동사표현과 메소드 이름이 들어가면 안 된다.
4. 경로 부분 중 변하는 부분은 유일한 값으로 대체한다.

## 1.3. REST API 설계 규칙
1. 슬래시(/)는 계층관계를 나타내는 데 사용한다.
2. URI 마지막 문자로 슬래시(/)를 포함하지 않는다.
3. URI가 길어질 경우 밑줄(_) 대신 하이픈(-)으로 가독성을 높인다.
4. 대문자 사용은 피한다.
5. 파일확장자는 포함하지 않고, Accept header를 대신 사용한다.

# 2. 요청 타입에 따른 분류
## 2.1. GET
## 2.2. POST
## 2.3. PUT

# 3. 요청 내용 및 대상에 따른 분류
아래에는 요청 내용과 대상에 따라 대응하는 HTTP request를 쓰고 response의 형식을 JSON으로 표현하였다.

표기법 참고: 값이 아니라 값의 종류(변수명)을 표현할 때 URI에서는 {variable}으로, JSON에서는 javascript 문법을 차용하여 ```${variable}```으로 표기하였다.   
## 3.1. Dataset의 list 요청
``` 
HTTP request:   
GET /api/v1/datasets

Response:
[${dataset_name1}, ${dataset_name2}, ...]
```

## 3.2. Dataset의 metadata 요청
Metadata에는 해당 dataset의 column list를 포함한 다양한 정보들이 포함된다. 자세한 내용은 아래의 response를 참고하자.
``` 
HTTP request:   
GET /api/v1/datasets/{data_name}

Response:   
{   
    “name”: ${dataset_name},        // Dataset의 이름: str   
    “source”: ${dataset_source},    // Dataset의 출처: str   
    “data_count”: ${data_count},    // Dataset의 총 data(row) 수: int   
    “created_time”: ${created_time},// Dataset의 생성 시간: Date   
    “modified_time”: ${mod_time},   // Dataset의 마지막 수정 시간: Date   
    “columns”: ${column_list},      // Dataset의 column list: list<ColumnDTO>
    (“data_samples”: list) (사용자가 raw 데이터 형식을 안다고 가정 - 추후 샘플 데이터를 보여주는 것으로 확장)
}
ColumnDTO
{
	“name”: ${column_name},         // Column의 이름: str
	“type”: ${column_data_type}	// Column의 datatype: str ("int", "string", ...)
}
404: not exist
```

## 3.3. Feature view 정의
Feature의 DTO와 feature view의 DTO

``` 
HTTP request:
POST /api/v1/feature-views/{dataset_name}	// 변경: 아래 feature view list 요청 부분과 인터페이스를 맞추기 위해 dataset_name을 추가하고 DTO에서 삭제하였다.
FeatureViewDTO
{
	“name”: ${view_name},			// Feature view의 이름: str
	“features”: ${feature_list}		// Feature view를 구성하는 feature의 목록:
						// list<FeatureDTO>
}
FeatureDTO
{
	“name”: ${feature_name},	// Feature의 이름: str
	"dataset_id": ${dataset_id}	// Dataset의 ID
	“column_name”: ${column_name}	// Feature를 실제로 채우는 dataset의 column 이름: str
	“data_type”: str (‘int’, ‘float’, ‘bool’, ‘date’, ‘str’, ‘loc’)
	“feature_type”: str (‘quantitative’, ‘categorical’, ‘ordinal’, ‘location’)
	"children": list<FeatureDTO>	// 복합 Feature의 경우 자식 Feature
}

Response:
200: success
409: already exist
```

## 3.3. Feature view list 요청
```
HTTP request:
GET /api/v1/feature-views/{dataset_name}

Response:
[${view_name1}, ${view_name2}, ... ]
404: not exist
```

## 3.4. Feature view 요청

```
HTTP request:
GET /api/v1/feature-views/{dataset_name}/{view_name}

Response:
{
	“name”: ${view_name},			// Feature view의 이름: str
	“features”: ${feature_list}		// View를 구성하는 feature의 list: list<FeatureDTO>
} 						// FeatureDTO는 Feature view 정의 때와 동일
404: not exist
str: ‘feature view does not exist’ or ‘dataset does not exist’	// 두 가지 case
```

## 3.5. Feature 요청 (통계량, 실데이터)

```
HTTP request:
GET /api/v1/feature-views/{dataset_name}/{view_name}/{feature_name} // 피처는 뷰에 종속
{
	“statistics”: ${statistic_list}	// 요청하는 통계량 목록: list<StatisticRequestDTO>
}
StatisticRequestDTO 
{
	“name”: ${statistic_name},	// 통계량의 이름: str
	“params”: ${parameter_list}	// 통계량을 구하는 데 사용되는 매개변수 리스트: dict
}

Response:
{
	“data_type”: ${data_type},		// Data type: str
	“feature_type”: ${feature_type},	// Feature type: str
	“null_count”: ${null_count},		// Null값의 수: int (null 이외에 NaN, NaT 등은 어떻게?)
	“statistics”: {
		“{feature_type}_basic”: {
			“min”: type or null
			“max”: type or null
			“stdev”: type or null
			“median”: type or null
			“q1”: type or null
			“q2”: type or null
			“q3”: type or null
		}
		“{statistic_name}”: {
		}
		“{statistic_name}”: {
		}
	…
	}
}
“boxplot”: {
	
}
“histogram”: {
	
}
“piechart”: {
	
}
```

