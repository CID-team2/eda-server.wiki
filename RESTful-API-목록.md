RESTful API 목록
=================

# 1. RESTful API란?
다음 링크의 글을 읽어보자. 정리는 나중에 할 것이다.
[링크](https://gmlwjd9405.github.io/2018/09/21/rest-and-restful.html)

# 2. 요청 타입에 따른 분류
## 2.1. GET
## 2.2. POST
## 2.3. PUT

# 3. 요청 대상에 따른 분류

## 3.1. Dataset의 list 요청
GET /api/v1/dataset/
Response
[‘dataset_name1’, ‘dataset_name2’, ...]

## 3.2. Dataset의 metadata 요청
Metadata에는 해당 dataset의 column list를 포함한 다양한 정보들이 포함된다. 자세한 내용은 아래의 response를 참고하자.
GET /api/v1/dataset/{data_name}
Response
{
	“name”: str
	“source”: str
	“data_count”: int
	“created_time”: date
	“modified_time”: date
	“columns”: list<ColumnDTO>
	(“data_samples”: list) (사용자가 raw 데이터 형식을 안다고 가정 - 추후 샘플 데이터를 보여주는 것으로 확장)
}
ColumnDTO
{
	“name”: str
	“type”: str
}
404: not exist

## 3.3. Feature view 정의
POST /api/v1/feature-view/
FeatureViewDTO
{
	“name”: str,
	“dataset_name”: str,
	“features”: list<Feature>,
}
FeatureDTO
{
	“name”: str
	“column_name”: str
	“column_name2”: str (for loc) Optional
	“data_type”: str (‘int’, ‘float’, ‘bool’, ‘date’, ‘str’, ‘loc’)
	“feature_type”: str (‘quantitative’, ‘categorical’, ‘ordinal’, ‘location’)
}
Response
200: success
409: already exist

## 3.3. Feature view list 요청
GET /api/v1/feature-view/{dataset_name}
Response
[‘view_name1’, ‘view_name2’, ... ]
404: not exist
Feature view 요청
GET /api/v1/feature-view/{dataset_name}/{featureview_name}
Response
{
	“name”: str,
	“dataset_name”: str,
	“features”: list<FeatureDTO>
} // FeatureDTO는 Feature view 정의 때와 동일
404: not exist
str: ‘feature view does not exist’ or ‘dataset does not exist’

## 3.4. Feature 요청 (통계량, 실데이터)
GET /api/v1/feature
{
	“dataset_name”: str,
	“feature_name”: str, (Optional)
	“statistics”: list<StatisticRequestDTO> (Optional)
}
StatisticRequestDTO 
{
	“name”: str
	“params”: dict
}
Response
{
	“data_type”: str,
	“feature_type”: str,
“null_count”: int (null, NaN, NaT)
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
