RESTful API 목록
=================

# 1. RESTful API란?
다음 링크의 글을 읽어보자. 정리는 나중에 할 것이다.
[링크](https://www.redhat.com/ko/topics/api/what-is-a-rest-api)

RESTful API 목록

Data set list 요청
GET /api/v1/dataset/
Response
[‘dataset_name1’, ‘dataset_name2’, ...]
Data set metadata(column list 포함) 요청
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
Feature view 정의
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
Feature view list 요청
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

Feature 요청 (통계량, 실데이터)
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
