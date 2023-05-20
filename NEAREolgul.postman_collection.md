{
	"info": {
		"_postman_id": "c4a1ff89-498c-4c38-b234-7ca92a8ea0cf",
		"name": "NEAREolgul",
		"schema": "https://schema.getpostman.com/json/collection/v2.1.0/collection.json",
		"_exporter_id": "16764936"
	},
	"item": [
		{
			"name": "00User",
			"item": [
				{
					"name": "01CreateUser",
					"request": {
						"method": "POST",
						"header": [],
						"body": {
							"mode": "raw",
							"raw": "{\n    \"user_id\": \"user-test\",\n    \"user_nm\": \"user-test-nm\",\n    \"user_pw\": \"user-test-pw\"\n}",
							"options": {
								"raw": {
									"language": "json"
								}
							}
						},
						"url": {
							"raw": "{{BASE_URL}}/user",
							"host": [
								"{{BASE_URL}}"
							],
							"path": [
								"user"
							]
						},
						"description": "# **유저 생성 API**\n\n**user_id**\n\n테스트 용으로 실제 입력하지 않음\n\n**team_id**\n\n**user_email**\n\n사용자 이메일\n\n**user_password**\n\n사용자 비밀번호\n\n**user_nm**\n\n사용자 이름"
					},
					"response": [
						{
							"name": "Success",
							"originalRequest": {
								"method": "POST",
								"header": [],
								"body": {
									"mode": "raw",
									"raw": "{\n    \"user_id\": \"bc4b8207-a580-42c6-a616-a709f7227f89\",\n    \"team_id\": \"46080afe-9074-4669-a913-15b79eff21c5\",\n    \"user_email\": \"kyeongwoo@islab.re.kr\",\n    \"user_password\": \"1234\",\n    \"user_nm\": \"오경우\"\n}",
									"options": {
										"raw": {
											"language": "json"
										}
									}
								},
								"url": {
									"raw": "{{BASE_URL}}/user",
									"host": [
										"{{BASE_URL}}"
									],
									"path": [
										"user"
									]
								}
							},
							"status": "Bad Request",
							"code": 400,
							"_postman_previewlanguage": "json",
							"header": [
								{
									"key": "X-Powered-By",
									"value": "Express"
								},
								{
									"key": "Access-Control-Allow-Origin",
									"value": "*"
								},
								{
									"key": "Content-Type",
									"value": "application/json; charset=utf-8"
								},
								{
									"key": "Content-Length",
									"value": "48"
								},
								{
									"key": "ETag",
									"value": "W/\"30-sXWfG9UjIqaVBfhfWBFAW3rrydg\""
								},
								{
									"key": "Date",
									"value": "Fri, 03 Mar 2023 09:11:58 GMT"
								},
								{
									"key": "Connection",
									"value": "keep-alive"
								},
								{
									"key": "Keep-Alive",
									"value": "timeout=5"
								}
							],
							"cookie": [],
							"body": "{\n    \"status\": 400,\n    \"message\": \"User Email is Invalid\"\n}"
						}
					]
				},
				{
					"name": "02GetUserList",
					"request": {
						"method": "GET",
						"header": [],
						"url": {
							"raw": "{{BASE_URL}}/user",
							"host": [
								"{{BASE_URL}}"
							],
							"path": [
								"user"
							]
						},
						"description": "# **유저 전체 목록 조회 API**"
					},
					"response": [
						{
							"name": "Success",
							"originalRequest": {
								"method": "GET",
								"header": [],
								"url": {
									"raw": "{{BASE_URL}}/user",
									"host": [
										"{{BASE_URL}}"
									],
									"path": [
										"user"
									]
								}
							},
							"status": "OK",
							"code": 200,
							"_postman_previewlanguage": "json",
							"header": [
								{
									"key": "X-Powered-By",
									"value": "Express"
								},
								{
									"key": "Access-Control-Allow-Origin",
									"value": "*"
								},
								{
									"key": "Content-Type",
									"value": "application/json; charset=utf-8"
								},
								{
									"key": "Content-Length",
									"value": "1058"
								},
								{
									"key": "ETag",
									"value": "W/\"422-UjtIOMvGinRMcA2I9SfYRlhdlIU\""
								},
								{
									"key": "Date",
									"value": "Fri, 03 Mar 2023 09:14:46 GMT"
								},
								{
									"key": "Connection",
									"value": "keep-alive"
								},
								{
									"key": "Keep-Alive",
									"value": "timeout=5"
								}
							],
							"cookie": [],
							"body": "{\n    \"status\": 200,\n    \"message\": \"success\",\n    \"data\": [\n        {\n            \"user_id\": \"4394ab89-b654-4c8d-8043-3337b497ca4a\",\n            \"team_id\": \"46080afe-9074-4669-a913-15b79eff21c5\",\n            \"user_divide\": \"NORMAL\",\n            \"user_email\": \"hanho@islab.re.kr\",\n            \"user_password\": \"112233\",\n            \"user_nm\": \"정한호\",\n            \"user_usage\": false,\n            \"created_at\": \"2023-03-02T23:50:04.000Z\",\n            \"modified_at\": \"2023-03-02T23:50:04.000Z\"\n        },\n        {\n            \"user_id\": \"e9e13ae0-d4c9-44c3-87f7-46f16378c098\",\n            \"team_id\": \"46080afe-9074-4669-a913-15b79eff21c5\",\n            \"user_divide\": \"NORMAL\",\n            \"user_email\": \"kyeongwoo@islab.re.kr\",\n            \"user_password\": \"$argon2id$v=19$m=65536,t=3,p=4$z08A+6baRPqp0BgahJQKHg$nhtVXjH8+R206KFkXleOiM7gUqMgvChjnTb9Q8ERrDs\",\n            \"user_nm\": \"오경우\",\n            \"user_usage\": true,\n            \"created_at\": \"2023-02-27T22:04:27.000Z\",\n            \"modified_at\": \"2023-02-27T22:04:27.000Z\"\n        },\n        {\n            \"user_id\": \"jaehan\",\n            \"team_id\": \"2\",\n            \"user_divide\": \"NORMAL\",\n            \"user_email\": \"gamil2\",\n            \"user_password\": \"$argon2id$v=19$m=65536,t=3,p=4$OMYS4dUjsnvXSBv3ftW/Iw$SGOdm6ZZWY3b1h1CbGi1HptMTYZuld1DaKsWo4ovvAk\",\n            \"user_nm\": \"jaehan\",\n            \"user_usage\": false,\n            \"created_at\": \"2023-02-27T21:40:52.000Z\",\n            \"modified_at\": \"2023-03-03T00:14:19.000Z\"\n        }\n    ]\n}"
						}
					]
				},
				{
					"name": "03GetUserInfo",
					"request": {
						"method": "GET",
						"header": [],
						"url": {
							"raw": "{{BASE_URL}}/user/:user_id",
							"host": [
								"{{BASE_URL}}"
							],
							"path": [
								"user",
								":user_id"
							],
							"variable": [
								{
									"key": "user_id",
									"value": "user-test"
								}
							]
						},
						"description": "# **유저 상세 정보 조회 API**"
					},
					"response": [
						{
							"name": "Success",
							"originalRequest": {
								"method": "GET",
								"header": [],
								"url": {
									"raw": "{{BASE_URL}}/user/:user_id",
									"host": [
										"{{BASE_URL}}"
									],
									"path": [
										"user",
										":user_id"
									],
									"variable": [
										{
											"key": "user_id",
											"value": "4394ab89-b654-4c8d-8043-3337b497ca4a"
										}
									]
								}
							},
							"status": "OK",
							"code": 200,
							"_postman_previewlanguage": "json",
							"header": [
								{
									"key": "X-Powered-By",
									"value": "Express"
								},
								{
									"key": "Access-Control-Allow-Origin",
									"value": "*"
								},
								{
									"key": "Content-Type",
									"value": "application/json; charset=utf-8"
								},
								{
									"key": "Content-Length",
									"value": "344"
								},
								{
									"key": "ETag",
									"value": "W/\"158-cxsKlkLgqVxnbm6EXiRShIzJJ7k\""
								},
								{
									"key": "Date",
									"value": "Fri, 03 Mar 2023 09:16:03 GMT"
								},
								{
									"key": "Connection",
									"value": "keep-alive"
								},
								{
									"key": "Keep-Alive",
									"value": "timeout=5"
								}
							],
							"cookie": [],
							"body": "{\n    \"status\": 200,\n    \"message\": \"success\",\n    \"data\": {\n        \"user_id\": \"4394ab89-b654-4c8d-8043-3337b497ca4a\",\n        \"team_id\": \"46080afe-9074-4669-a913-15b79eff21c5\",\n        \"user_divide\": \"NORMAL\",\n        \"user_email\": \"hanho@islab.re.kr\",\n        \"user_password\": \"112233\",\n        \"user_nm\": \"정한호\",\n        \"user_usage\": false,\n        \"created_at\": \"2023-03-02T23:50:04.000Z\",\n        \"modified_at\": \"2023-03-02T23:50:04.000Z\"\n    }\n}"
						},
						{
							"name": "Failer",
							"originalRequest": {
								"method": "GET",
								"header": [],
								"url": {
									"raw": "{{BASE_URL}}/user/:user_id",
									"host": [
										"{{BASE_URL}}"
									],
									"path": [
										"user",
										":user_id"
									],
									"variable": [
										{
											"key": "user_id",
											"value": "bc4b8207-a580-42c6-a616-a709f7227f89"
										}
									]
								}
							},
							"status": "Bad Request",
							"code": 400,
							"_postman_previewlanguage": "json",
							"header": [
								{
									"key": "X-Powered-By",
									"value": "Express"
								},
								{
									"key": "Access-Control-Allow-Origin",
									"value": "*"
								},
								{
									"key": "Content-Type",
									"value": "application/json; charset=utf-8"
								},
								{
									"key": "Content-Length",
									"value": "172"
								},
								{
									"key": "ETag",
									"value": "W/\"ac-y4I+z8I/yt+V1VB08lP+zuHUdkY\""
								},
								{
									"key": "Date",
									"value": "Fri, 03 Mar 2023 09:15:20 GMT"
								},
								{
									"key": "Connection",
									"value": "keep-alive"
								},
								{
									"key": "Keep-Alive",
									"value": "timeout=5"
								}
							],
							"cookie": [],
							"body": "{\n    \"status\": 400,\n    \"message\": \"Could not find any entity of type \\\"User\\\" matching: {\\n    \\\"where\\\": {\\n        \\\"user_id\\\": \\\"bc4b8207-a580-42c6-a616-a709f7227f89\\\"\\n    }\\n}\"\n}"
						}
					]
				},
				{
					"name": "04UdpateUser",
					"request": {
						"method": "PUT",
						"header": [],
						"body": {
							"mode": "raw",
							"raw": "{\n    \"user_id\": \"user-test\",\n    \"user_nm\": \"after-user-test-nm\",\n    \"user_pw\": \"after-user-test-pw\",\n    \"near_addr\": \"nearrrrr\",\n    \"is_artist\": true\n}",
							"options": {
								"raw": {
									"language": "json"
								}
							}
						},
						"url": {
							"raw": "{{BASE_URL}}/user",
							"host": [
								"{{BASE_URL}}"
							],
							"path": [
								"user"
							]
						},
						"description": "# **유저 정보 수정 API**\n\n**user_id**\n\n**user_password**\n\n**user_nm**\n\n수정할 유저 이름"
					},
					"response": []
				},
				{
					"name": "05DeleteUser",
					"request": {
						"method": "DELETE",
						"header": [],
						"url": {
							"raw": "{{BASE_URL}}/user/:user_id",
							"host": [
								"{{BASE_URL}}"
							],
							"path": [
								"user",
								":user_id"
							],
							"variable": [
								{
									"key": "user_id",
									"value": "user-test"
								}
							]
						}
					},
					"response": [
						{
							"name": "Success",
							"originalRequest": {
								"method": "DELETE",
								"header": [],
								"url": {
									"raw": "{{BASE_URL}}/user/:user_id",
									"host": [
										"{{BASE_URL}}"
									],
									"path": [
										"user",
										":user_id"
									],
									"variable": [
										{
											"key": "user_id",
											"value": "bc4b8207-a580-42c6-a616-a709f7227f89"
										}
									]
								}
							},
							"status": "OK",
							"code": 200,
							"_postman_previewlanguage": "json",
							"header": [
								{
									"key": "X-Powered-By",
									"value": "Express"
								},
								{
									"key": "Access-Control-Allow-Origin",
									"value": "*"
								},
								{
									"key": "Content-Type",
									"value": "application/json; charset=utf-8"
								},
								{
									"key": "Content-Length",
									"value": "84"
								},
								{
									"key": "ETag",
									"value": "W/\"54-+bS4GZBTmupnzk0r5DkEx8SZPo0\""
								},
								{
									"key": "Date",
									"value": "Fri, 03 Mar 2023 09:14:19 GMT"
								},
								{
									"key": "Connection",
									"value": "keep-alive"
								},
								{
									"key": "Keep-Alive",
									"value": "timeout=5"
								}
							],
							"cookie": [],
							"body": "{\n    \"status\": 200,\n    \"message\": \"success\",\n    \"data\": {\n        \"generatedMaps\": [],\n        \"raw\": [],\n        \"affected\": 1\n    }\n}"
						},
						{
							"name": "Failer",
							"originalRequest": {
								"method": "DELETE",
								"header": [],
								"url": {
									"raw": "{{BASE_URL}}/user/:user_id",
									"host": [
										"{{BASE_URL}}"
									],
									"path": [
										"user",
										":user_id"
									],
									"variable": [
										{
											"key": "user_id",
											"value": "jaehan2"
										}
									]
								}
							},
							"status": "Bad Request",
							"code": 400,
							"_postman_previewlanguage": "json",
							"header": [
								{
									"key": "X-Powered-By",
									"value": "Express"
								},
								{
									"key": "Access-Control-Allow-Origin",
									"value": "*"
								},
								{
									"key": "Content-Type",
									"value": "application/json; charset=utf-8"
								},
								{
									"key": "Content-Length",
									"value": "143"
								},
								{
									"key": "ETag",
									"value": "W/\"8f-ICnHGSff5c9FxQysAen+ML/LY0Y\""
								},
								{
									"key": "Date",
									"value": "Fri, 03 Mar 2023 09:21:44 GMT"
								},
								{
									"key": "Connection",
									"value": "keep-alive"
								},
								{
									"key": "Keep-Alive",
									"value": "timeout=5"
								}
							],
							"cookie": [],
							"body": "{\n    \"status\": 400,\n    \"message\": \"Could not find any entity of type \\\"User\\\" matching: {\\n    \\\"where\\\": {\\n        \\\"user_id\\\": \\\"jaehan2\\\"\\n    }\\n}\"\n}"
						}
					]
				}
			]
		},
		{
			"name": "01Content",
			"item": [
				{
					"name": "01CreateContent",
					"request": {
						"method": "POST",
						"header": [],
						"body": {
							"mode": "raw",
							"raw": "{\n    \"content_id\": \"content-test\",\n    \"user_id\": \"user-test\",\n    \"content_title\": \"content-test-title\",\n    \"content_desc\": \"content-test-desc\",\n    \"content_price\": 0\n}",
							"options": {
								"raw": {
									"language": "json"
								}
							}
						},
						"url": {
							"raw": "{{BASE_URL}}/content",
							"host": [
								"{{BASE_URL}}"
							],
							"path": [
								"content"
							]
						},
						"description": "# **유저 생성 API**\n\n**user_id**\n\n테스트 용으로 실제 입력하지 않음\n\n**team_id**\n\n**user_email**\n\n사용자 이메일\n\n**user_password**\n\n사용자 비밀번호\n\n**user_nm**\n\n사용자 이름"
					},
					"response": [
						{
							"name": "Success",
							"originalRequest": {
								"method": "POST",
								"header": [],
								"body": {
									"mode": "raw",
									"raw": "{\n    \"user_id\": \"bc4b8207-a580-42c6-a616-a709f7227f89\",\n    \"team_id\": \"46080afe-9074-4669-a913-15b79eff21c5\",\n    \"user_email\": \"kyeongwoo@islab.re.kr\",\n    \"user_password\": \"1234\",\n    \"user_nm\": \"오경우\"\n}",
									"options": {
										"raw": {
											"language": "json"
										}
									}
								},
								"url": {
									"raw": "{{BASE_URL}}/user",
									"host": [
										"{{BASE_URL}}"
									],
									"path": [
										"user"
									]
								}
							},
							"status": "Bad Request",
							"code": 400,
							"_postman_previewlanguage": "json",
							"header": [
								{
									"key": "X-Powered-By",
									"value": "Express"
								},
								{
									"key": "Access-Control-Allow-Origin",
									"value": "*"
								},
								{
									"key": "Content-Type",
									"value": "application/json; charset=utf-8"
								},
								{
									"key": "Content-Length",
									"value": "48"
								},
								{
									"key": "ETag",
									"value": "W/\"30-sXWfG9UjIqaVBfhfWBFAW3rrydg\""
								},
								{
									"key": "Date",
									"value": "Fri, 03 Mar 2023 09:11:58 GMT"
								},
								{
									"key": "Connection",
									"value": "keep-alive"
								},
								{
									"key": "Keep-Alive",
									"value": "timeout=5"
								}
							],
							"cookie": [],
							"body": "{\n    \"status\": 400,\n    \"message\": \"User Email is Invalid\"\n}"
						}
					]
				},
				{
					"name": "02GetContentList",
					"request": {
						"method": "GET",
						"header": [],
						"url": {
							"raw": "{{BASE_URL}}/content",
							"host": [
								"{{BASE_URL}}"
							],
							"path": [
								"content"
							]
						},
						"description": "# **유저 전체 목록 조회 API**"
					},
					"response": [
						{
							"name": "Success",
							"originalRequest": {
								"method": "GET",
								"header": [],
								"url": {
									"raw": "{{BASE_URL}}/user",
									"host": [
										"{{BASE_URL}}"
									],
									"path": [
										"user"
									]
								}
							},
							"status": "OK",
							"code": 200,
							"_postman_previewlanguage": "json",
							"header": [
								{
									"key": "X-Powered-By",
									"value": "Express"
								},
								{
									"key": "Access-Control-Allow-Origin",
									"value": "*"
								},
								{
									"key": "Content-Type",
									"value": "application/json; charset=utf-8"
								},
								{
									"key": "Content-Length",
									"value": "1058"
								},
								{
									"key": "ETag",
									"value": "W/\"422-UjtIOMvGinRMcA2I9SfYRlhdlIU\""
								},
								{
									"key": "Date",
									"value": "Fri, 03 Mar 2023 09:14:46 GMT"
								},
								{
									"key": "Connection",
									"value": "keep-alive"
								},
								{
									"key": "Keep-Alive",
									"value": "timeout=5"
								}
							],
							"cookie": [],
							"body": "{\n    \"status\": 200,\n    \"message\": \"success\",\n    \"data\": [\n        {\n            \"user_id\": \"4394ab89-b654-4c8d-8043-3337b497ca4a\",\n            \"team_id\": \"46080afe-9074-4669-a913-15b79eff21c5\",\n            \"user_divide\": \"NORMAL\",\n            \"user_email\": \"hanho@islab.re.kr\",\n            \"user_password\": \"112233\",\n            \"user_nm\": \"정한호\",\n            \"user_usage\": false,\n            \"created_at\": \"2023-03-02T23:50:04.000Z\",\n            \"modified_at\": \"2023-03-02T23:50:04.000Z\"\n        },\n        {\n            \"user_id\": \"e9e13ae0-d4c9-44c3-87f7-46f16378c098\",\n            \"team_id\": \"46080afe-9074-4669-a913-15b79eff21c5\",\n            \"user_divide\": \"NORMAL\",\n            \"user_email\": \"kyeongwoo@islab.re.kr\",\n            \"user_password\": \"$argon2id$v=19$m=65536,t=3,p=4$z08A+6baRPqp0BgahJQKHg$nhtVXjH8+R206KFkXleOiM7gUqMgvChjnTb9Q8ERrDs\",\n            \"user_nm\": \"오경우\",\n            \"user_usage\": true,\n            \"created_at\": \"2023-02-27T22:04:27.000Z\",\n            \"modified_at\": \"2023-02-27T22:04:27.000Z\"\n        },\n        {\n            \"user_id\": \"jaehan\",\n            \"team_id\": \"2\",\n            \"user_divide\": \"NORMAL\",\n            \"user_email\": \"gamil2\",\n            \"user_password\": \"$argon2id$v=19$m=65536,t=3,p=4$OMYS4dUjsnvXSBv3ftW/Iw$SGOdm6ZZWY3b1h1CbGi1HptMTYZuld1DaKsWo4ovvAk\",\n            \"user_nm\": \"jaehan\",\n            \"user_usage\": false,\n            \"created_at\": \"2023-02-27T21:40:52.000Z\",\n            \"modified_at\": \"2023-03-03T00:14:19.000Z\"\n        }\n    ]\n}"
						}
					]
				},
				{
					"name": "03GetContentInfo",
					"request": {
						"method": "GET",
						"header": [],
						"url": {
							"raw": "{{BASE_URL}}/content/:content_id",
							"host": [
								"{{BASE_URL}}"
							],
							"path": [
								"content",
								":content_id"
							],
							"variable": [
								{
									"key": "content_id",
									"value": "content-test"
								}
							]
						},
						"description": "# **유저 상세 정보 조회 API**"
					},
					"response": [
						{
							"name": "Success",
							"originalRequest": {
								"method": "GET",
								"header": [],
								"url": {
									"raw": "{{BASE_URL}}/user/:user_id",
									"host": [
										"{{BASE_URL}}"
									],
									"path": [
										"user",
										":user_id"
									],
									"variable": [
										{
											"key": "user_id",
											"value": "4394ab89-b654-4c8d-8043-3337b497ca4a"
										}
									]
								}
							},
							"status": "OK",
							"code": 200,
							"_postman_previewlanguage": "json",
							"header": [
								{
									"key": "X-Powered-By",
									"value": "Express"
								},
								{
									"key": "Access-Control-Allow-Origin",
									"value": "*"
								},
								{
									"key": "Content-Type",
									"value": "application/json; charset=utf-8"
								},
								{
									"key": "Content-Length",
									"value": "344"
								},
								{
									"key": "ETag",
									"value": "W/\"158-cxsKlkLgqVxnbm6EXiRShIzJJ7k\""
								},
								{
									"key": "Date",
									"value": "Fri, 03 Mar 2023 09:16:03 GMT"
								},
								{
									"key": "Connection",
									"value": "keep-alive"
								},
								{
									"key": "Keep-Alive",
									"value": "timeout=5"
								}
							],
							"cookie": [],
							"body": "{\n    \"status\": 200,\n    \"message\": \"success\",\n    \"data\": {\n        \"user_id\": \"4394ab89-b654-4c8d-8043-3337b497ca4a\",\n        \"team_id\": \"46080afe-9074-4669-a913-15b79eff21c5\",\n        \"user_divide\": \"NORMAL\",\n        \"user_email\": \"hanho@islab.re.kr\",\n        \"user_password\": \"112233\",\n        \"user_nm\": \"정한호\",\n        \"user_usage\": false,\n        \"created_at\": \"2023-03-02T23:50:04.000Z\",\n        \"modified_at\": \"2023-03-02T23:50:04.000Z\"\n    }\n}"
						},
						{
							"name": "Failer",
							"originalRequest": {
								"method": "GET",
								"header": [],
								"url": {
									"raw": "{{BASE_URL}}/user/:user_id",
									"host": [
										"{{BASE_URL}}"
									],
									"path": [
										"user",
										":user_id"
									],
									"variable": [
										{
											"key": "user_id",
											"value": "bc4b8207-a580-42c6-a616-a709f7227f89"
										}
									]
								}
							},
							"status": "Bad Request",
							"code": 400,
							"_postman_previewlanguage": "json",
							"header": [
								{
									"key": "X-Powered-By",
									"value": "Express"
								},
								{
									"key": "Access-Control-Allow-Origin",
									"value": "*"
								},
								{
									"key": "Content-Type",
									"value": "application/json; charset=utf-8"
								},
								{
									"key": "Content-Length",
									"value": "172"
								},
								{
									"key": "ETag",
									"value": "W/\"ac-y4I+z8I/yt+V1VB08lP+zuHUdkY\""
								},
								{
									"key": "Date",
									"value": "Fri, 03 Mar 2023 09:15:20 GMT"
								},
								{
									"key": "Connection",
									"value": "keep-alive"
								},
								{
									"key": "Keep-Alive",
									"value": "timeout=5"
								}
							],
							"cookie": [],
							"body": "{\n    \"status\": 400,\n    \"message\": \"Could not find any entity of type \\\"User\\\" matching: {\\n    \\\"where\\\": {\\n        \\\"user_id\\\": \\\"bc4b8207-a580-42c6-a616-a709f7227f89\\\"\\n    }\\n}\"\n}"
						}
					]
				},
				{
					"name": "04UdpateContent",
					"request": {
						"method": "PUT",
						"header": [],
						"body": {
							"mode": "raw",
							"raw": "{\n    \"content_id\": \"content-test\",\n    \"user_id\": \"user-test\",\n    \"content_title\": \"after-content-test-title\",\n    \"content_desc\": \"after-content-test-desc\",\n    \"content_price\": 100,\n    \"is_sell\": true,\n    \"content_paint\": \"123 456\"\n}",
							"options": {
								"raw": {
									"language": "json"
								}
							}
						},
						"url": {
							"raw": "{{BASE_URL}}/content",
							"host": [
								"{{BASE_URL}}"
							],
							"path": [
								"content"
							]
						},
						"description": "# **유저 정보 수정 API**\n\n**user_id**\n\n**user_password**\n\n**user_nm**\n\n수정할 유저 이름"
					},
					"response": []
				},
				{
					"name": "05DeleteContent",
					"request": {
						"method": "DELETE",
						"header": [],
						"url": {
							"raw": "{{BASE_URL}}/content/:content_id",
							"host": [
								"{{BASE_URL}}"
							],
							"path": [
								"content",
								":content_id"
							],
							"variable": [
								{
									"key": "content_id",
									"value": "content-test"
								}
							]
						}
					},
					"response": [
						{
							"name": "Success",
							"originalRequest": {
								"method": "DELETE",
								"header": [],
								"url": {
									"raw": "{{BASE_URL}}/user/:user_id",
									"host": [
										"{{BASE_URL}}"
									],
									"path": [
										"user",
										":user_id"
									],
									"variable": [
										{
											"key": "user_id",
											"value": "bc4b8207-a580-42c6-a616-a709f7227f89"
										}
									]
								}
							},
							"status": "OK",
							"code": 200,
							"_postman_previewlanguage": "json",
							"header": [
								{
									"key": "X-Powered-By",
									"value": "Express"
								},
								{
									"key": "Access-Control-Allow-Origin",
									"value": "*"
								},
								{
									"key": "Content-Type",
									"value": "application/json; charset=utf-8"
								},
								{
									"key": "Content-Length",
									"value": "84"
								},
								{
									"key": "ETag",
									"value": "W/\"54-+bS4GZBTmupnzk0r5DkEx8SZPo0\""
								},
								{
									"key": "Date",
									"value": "Fri, 03 Mar 2023 09:14:19 GMT"
								},
								{
									"key": "Connection",
									"value": "keep-alive"
								},
								{
									"key": "Keep-Alive",
									"value": "timeout=5"
								}
							],
							"cookie": [],
							"body": "{\n    \"status\": 200,\n    \"message\": \"success\",\n    \"data\": {\n        \"generatedMaps\": [],\n        \"raw\": [],\n        \"affected\": 1\n    }\n}"
						},
						{
							"name": "Failer",
							"originalRequest": {
								"method": "DELETE",
								"header": [],
								"url": {
									"raw": "{{BASE_URL}}/user/:user_id",
									"host": [
										"{{BASE_URL}}"
									],
									"path": [
										"user",
										":user_id"
									],
									"variable": [
										{
											"key": "user_id",
											"value": "jaehan2"
										}
									]
								}
							},
							"status": "Bad Request",
							"code": 400,
							"_postman_previewlanguage": "json",
							"header": [
								{
									"key": "X-Powered-By",
									"value": "Express"
								},
								{
									"key": "Access-Control-Allow-Origin",
									"value": "*"
								},
								{
									"key": "Content-Type",
									"value": "application/json; charset=utf-8"
								},
								{
									"key": "Content-Length",
									"value": "143"
								},
								{
									"key": "ETag",
									"value": "W/\"8f-ICnHGSff5c9FxQysAen+ML/LY0Y\""
								},
								{
									"key": "Date",
									"value": "Fri, 03 Mar 2023 09:21:44 GMT"
								},
								{
									"key": "Connection",
									"value": "keep-alive"
								},
								{
									"key": "Keep-Alive",
									"value": "timeout=5"
								}
							],
							"cookie": [],
							"body": "{\n    \"status\": 400,\n    \"message\": \"Could not find any entity of type \\\"User\\\" matching: {\\n    \\\"where\\\": {\\n        \\\"user_id\\\": \\\"jaehan2\\\"\\n    }\\n}\"\n}"
						}
					]
				}
			]
		},
		{
			"name": "02Auction",
			"item": [
				{
					"name": "01CreateAuction",
					"request": {
						"method": "POST",
						"header": [],
						"body": {
							"mode": "raw",
							"raw": "{\n    \"auction_id\": \"auction-test\",\n    \"content_id\": \"content-test\",\n    \"auction_title\": \"auction-test-title\",\n    \"auction_desc\": \"auction-test-desc\",\n    \"auction_start\": \"2023-05-20T07:28:05.000Z\",\n    \"auction_deadline\": \"2023-05-20T07:28:05.000Z\",\n    \"min_price\": \"10\",\n    \"purchase_price\": \"30\"\n}",
							"options": {
								"raw": {
									"language": "json"
								}
							}
						},
						"url": {
							"raw": "{{BASE_URL}}/auction",
							"host": [
								"{{BASE_URL}}"
							],
							"path": [
								"auction"
							]
						},
						"description": "# **유저 생성 API**\n\n**user_id**\n\n테스트 용으로 실제 입력하지 않음\n\n**team_id**\n\n**user_email**\n\n사용자 이메일\n\n**user_password**\n\n사용자 비밀번호\n\n**user_nm**\n\n사용자 이름"
					},
					"response": [
						{
							"name": "Success",
							"originalRequest": {
								"method": "POST",
								"header": [],
								"body": {
									"mode": "raw",
									"raw": "{\n    \"user_id\": \"bc4b8207-a580-42c6-a616-a709f7227f89\",\n    \"team_id\": \"46080afe-9074-4669-a913-15b79eff21c5\",\n    \"user_email\": \"kyeongwoo@islab.re.kr\",\n    \"user_password\": \"1234\",\n    \"user_nm\": \"오경우\"\n}",
									"options": {
										"raw": {
											"language": "json"
										}
									}
								},
								"url": {
									"raw": "{{BASE_URL}}/user",
									"host": [
										"{{BASE_URL}}"
									],
									"path": [
										"user"
									]
								}
							},
							"status": "Bad Request",
							"code": 400,
							"_postman_previewlanguage": "json",
							"header": [
								{
									"key": "X-Powered-By",
									"value": "Express"
								},
								{
									"key": "Access-Control-Allow-Origin",
									"value": "*"
								},
								{
									"key": "Content-Type",
									"value": "application/json; charset=utf-8"
								},
								{
									"key": "Content-Length",
									"value": "48"
								},
								{
									"key": "ETag",
									"value": "W/\"30-sXWfG9UjIqaVBfhfWBFAW3rrydg\""
								},
								{
									"key": "Date",
									"value": "Fri, 03 Mar 2023 09:11:58 GMT"
								},
								{
									"key": "Connection",
									"value": "keep-alive"
								},
								{
									"key": "Keep-Alive",
									"value": "timeout=5"
								}
							],
							"cookie": [],
							"body": "{\n    \"status\": 400,\n    \"message\": \"User Email is Invalid\"\n}"
						}
					]
				},
				{
					"name": "02GetAuctionList",
					"request": {
						"method": "GET",
						"header": [],
						"url": {
							"raw": "{{BASE_URL}}/auction",
							"host": [
								"{{BASE_URL}}"
							],
							"path": [
								"auction"
							]
						},
						"description": "# **유저 전체 목록 조회 API**"
					},
					"response": [
						{
							"name": "Success",
							"originalRequest": {
								"method": "GET",
								"header": [],
								"url": {
									"raw": "{{BASE_URL}}/user",
									"host": [
										"{{BASE_URL}}"
									],
									"path": [
										"user"
									]
								}
							},
							"status": "OK",
							"code": 200,
							"_postman_previewlanguage": "json",
							"header": [
								{
									"key": "X-Powered-By",
									"value": "Express"
								},
								{
									"key": "Access-Control-Allow-Origin",
									"value": "*"
								},
								{
									"key": "Content-Type",
									"value": "application/json; charset=utf-8"
								},
								{
									"key": "Content-Length",
									"value": "1058"
								},
								{
									"key": "ETag",
									"value": "W/\"422-UjtIOMvGinRMcA2I9SfYRlhdlIU\""
								},
								{
									"key": "Date",
									"value": "Fri, 03 Mar 2023 09:14:46 GMT"
								},
								{
									"key": "Connection",
									"value": "keep-alive"
								},
								{
									"key": "Keep-Alive",
									"value": "timeout=5"
								}
							],
							"cookie": [],
							"body": "{\n    \"status\": 200,\n    \"message\": \"success\",\n    \"data\": [\n        {\n            \"user_id\": \"4394ab89-b654-4c8d-8043-3337b497ca4a\",\n            \"team_id\": \"46080afe-9074-4669-a913-15b79eff21c5\",\n            \"user_divide\": \"NORMAL\",\n            \"user_email\": \"hanho@islab.re.kr\",\n            \"user_password\": \"112233\",\n            \"user_nm\": \"정한호\",\n            \"user_usage\": false,\n            \"created_at\": \"2023-03-02T23:50:04.000Z\",\n            \"modified_at\": \"2023-03-02T23:50:04.000Z\"\n        },\n        {\n            \"user_id\": \"e9e13ae0-d4c9-44c3-87f7-46f16378c098\",\n            \"team_id\": \"46080afe-9074-4669-a913-15b79eff21c5\",\n            \"user_divide\": \"NORMAL\",\n            \"user_email\": \"kyeongwoo@islab.re.kr\",\n            \"user_password\": \"$argon2id$v=19$m=65536,t=3,p=4$z08A+6baRPqp0BgahJQKHg$nhtVXjH8+R206KFkXleOiM7gUqMgvChjnTb9Q8ERrDs\",\n            \"user_nm\": \"오경우\",\n            \"user_usage\": true,\n            \"created_at\": \"2023-02-27T22:04:27.000Z\",\n            \"modified_at\": \"2023-02-27T22:04:27.000Z\"\n        },\n        {\n            \"user_id\": \"jaehan\",\n            \"team_id\": \"2\",\n            \"user_divide\": \"NORMAL\",\n            \"user_email\": \"gamil2\",\n            \"user_password\": \"$argon2id$v=19$m=65536,t=3,p=4$OMYS4dUjsnvXSBv3ftW/Iw$SGOdm6ZZWY3b1h1CbGi1HptMTYZuld1DaKsWo4ovvAk\",\n            \"user_nm\": \"jaehan\",\n            \"user_usage\": false,\n            \"created_at\": \"2023-02-27T21:40:52.000Z\",\n            \"modified_at\": \"2023-03-03T00:14:19.000Z\"\n        }\n    ]\n}"
						}
					]
				},
				{
					"name": "03GetAuctionInfo",
					"request": {
						"method": "GET",
						"header": [],
						"url": {
							"raw": "{{BASE_URL}}/auction/:auction_id",
							"host": [
								"{{BASE_URL}}"
							],
							"path": [
								"auction",
								":auction_id"
							],
							"variable": [
								{
									"key": "auction_id",
									"value": null
								}
							]
						},
						"description": "# **유저 상세 정보 조회 API**"
					},
					"response": [
						{
							"name": "Success",
							"originalRequest": {
								"method": "GET",
								"header": [],
								"url": {
									"raw": "{{BASE_URL}}/user/:user_id",
									"host": [
										"{{BASE_URL}}"
									],
									"path": [
										"user",
										":user_id"
									],
									"variable": [
										{
											"key": "user_id",
											"value": "4394ab89-b654-4c8d-8043-3337b497ca4a"
										}
									]
								}
							},
							"status": "OK",
							"code": 200,
							"_postman_previewlanguage": "json",
							"header": [
								{
									"key": "X-Powered-By",
									"value": "Express"
								},
								{
									"key": "Access-Control-Allow-Origin",
									"value": "*"
								},
								{
									"key": "Content-Type",
									"value": "application/json; charset=utf-8"
								},
								{
									"key": "Content-Length",
									"value": "344"
								},
								{
									"key": "ETag",
									"value": "W/\"158-cxsKlkLgqVxnbm6EXiRShIzJJ7k\""
								},
								{
									"key": "Date",
									"value": "Fri, 03 Mar 2023 09:16:03 GMT"
								},
								{
									"key": "Connection",
									"value": "keep-alive"
								},
								{
									"key": "Keep-Alive",
									"value": "timeout=5"
								}
							],
							"cookie": [],
							"body": "{\n    \"status\": 200,\n    \"message\": \"success\",\n    \"data\": {\n        \"user_id\": \"4394ab89-b654-4c8d-8043-3337b497ca4a\",\n        \"team_id\": \"46080afe-9074-4669-a913-15b79eff21c5\",\n        \"user_divide\": \"NORMAL\",\n        \"user_email\": \"hanho@islab.re.kr\",\n        \"user_password\": \"112233\",\n        \"user_nm\": \"정한호\",\n        \"user_usage\": false,\n        \"created_at\": \"2023-03-02T23:50:04.000Z\",\n        \"modified_at\": \"2023-03-02T23:50:04.000Z\"\n    }\n}"
						},
						{
							"name": "Failer",
							"originalRequest": {
								"method": "GET",
								"header": [],
								"url": {
									"raw": "{{BASE_URL}}/user/:user_id",
									"host": [
										"{{BASE_URL}}"
									],
									"path": [
										"user",
										":user_id"
									],
									"variable": [
										{
											"key": "user_id",
											"value": "bc4b8207-a580-42c6-a616-a709f7227f89"
										}
									]
								}
							},
							"status": "Bad Request",
							"code": 400,
							"_postman_previewlanguage": "json",
							"header": [
								{
									"key": "X-Powered-By",
									"value": "Express"
								},
								{
									"key": "Access-Control-Allow-Origin",
									"value": "*"
								},
								{
									"key": "Content-Type",
									"value": "application/json; charset=utf-8"
								},
								{
									"key": "Content-Length",
									"value": "172"
								},
								{
									"key": "ETag",
									"value": "W/\"ac-y4I+z8I/yt+V1VB08lP+zuHUdkY\""
								},
								{
									"key": "Date",
									"value": "Fri, 03 Mar 2023 09:15:20 GMT"
								},
								{
									"key": "Connection",
									"value": "keep-alive"
								},
								{
									"key": "Keep-Alive",
									"value": "timeout=5"
								}
							],
							"cookie": [],
							"body": "{\n    \"status\": 400,\n    \"message\": \"Could not find any entity of type \\\"User\\\" matching: {\\n    \\\"where\\\": {\\n        \\\"user_id\\\": \\\"bc4b8207-a580-42c6-a616-a709f7227f89\\\"\\n    }\\n}\"\n}"
						}
					]
				},
				{
					"name": "04UdpateAuction",
					"request": {
						"method": "PUT",
						"header": [],
						"body": {
							"mode": "raw",
							"raw": "{\n    \"auction_id\": \"auction-test\",\n    \"content_id\": \"content-test\",\n    \"auction_title\": \"after-auction-test-title\",\n    \"auction_desc\": \"after-auction-test-desc\",\n    \"auction_start\": \"2023-05-21T07:28:05.000Z\",\n    \"auction_deadline\": \"2023-05-22T07:28:05.000Z\",\n    \"min_price\": \"10\",\n    \"purchase_price\": \"30\"\n}",
							"options": {
								"raw": {
									"language": "json"
								}
							}
						},
						"url": {
							"raw": "{{BASE_URL}}/auction",
							"host": [
								"{{BASE_URL}}"
							],
							"path": [
								"auction"
							]
						},
						"description": "# **유저 정보 수정 API**\n\n**user_id**\n\n**user_password**\n\n**user_nm**\n\n수정할 유저 이름"
					},
					"response": []
				},
				{
					"name": "05DeleteAuction",
					"request": {
						"method": "DELETE",
						"header": [],
						"url": {
							"raw": "{{BASE_URL}}/auction/:auction_id",
							"host": [
								"{{BASE_URL}}"
							],
							"path": [
								"auction",
								":auction_id"
							],
							"variable": [
								{
									"key": "auction_id",
									"value": null
								}
							]
						}
					},
					"response": [
						{
							"name": "Success",
							"originalRequest": {
								"method": "DELETE",
								"header": [],
								"url": {
									"raw": "{{BASE_URL}}/user/:user_id",
									"host": [
										"{{BASE_URL}}"
									],
									"path": [
										"user",
										":user_id"
									],
									"variable": [
										{
											"key": "user_id",
											"value": "bc4b8207-a580-42c6-a616-a709f7227f89"
										}
									]
								}
							},
							"status": "OK",
							"code": 200,
							"_postman_previewlanguage": "json",
							"header": [
								{
									"key": "X-Powered-By",
									"value": "Express"
								},
								{
									"key": "Access-Control-Allow-Origin",
									"value": "*"
								},
								{
									"key": "Content-Type",
									"value": "application/json; charset=utf-8"
								},
								{
									"key": "Content-Length",
									"value": "84"
								},
								{
									"key": "ETag",
									"value": "W/\"54-+bS4GZBTmupnzk0r5DkEx8SZPo0\""
								},
								{
									"key": "Date",
									"value": "Fri, 03 Mar 2023 09:14:19 GMT"
								},
								{
									"key": "Connection",
									"value": "keep-alive"
								},
								{
									"key": "Keep-Alive",
									"value": "timeout=5"
								}
							],
							"cookie": [],
							"body": "{\n    \"status\": 200,\n    \"message\": \"success\",\n    \"data\": {\n        \"generatedMaps\": [],\n        \"raw\": [],\n        \"affected\": 1\n    }\n}"
						},
						{
							"name": "Failer",
							"originalRequest": {
								"method": "DELETE",
								"header": [],
								"url": {
									"raw": "{{BASE_URL}}/user/:user_id",
									"host": [
										"{{BASE_URL}}"
									],
									"path": [
										"user",
										":user_id"
									],
									"variable": [
										{
											"key": "user_id",
											"value": "jaehan2"
										}
									]
								}
							},
							"status": "Bad Request",
							"code": 400,
							"_postman_previewlanguage": "json",
							"header": [
								{
									"key": "X-Powered-By",
									"value": "Express"
								},
								{
									"key": "Access-Control-Allow-Origin",
									"value": "*"
								},
								{
									"key": "Content-Type",
									"value": "application/json; charset=utf-8"
								},
								{
									"key": "Content-Length",
									"value": "143"
								},
								{
									"key": "ETag",
									"value": "W/\"8f-ICnHGSff5c9FxQysAen+ML/LY0Y\""
								},
								{
									"key": "Date",
									"value": "Fri, 03 Mar 2023 09:21:44 GMT"
								},
								{
									"key": "Connection",
									"value": "keep-alive"
								},
								{
									"key": "Keep-Alive",
									"value": "timeout=5"
								}
							],
							"cookie": [],
							"body": "{\n    \"status\": 400,\n    \"message\": \"Could not find any entity of type \\\"User\\\" matching: {\\n    \\\"where\\\": {\\n        \\\"user_id\\\": \\\"jaehan2\\\"\\n    }\\n}\"\n}"
						}
					]
				}
			]
		},
		{
			"name": "03Bid",
			"item": [
				{
					"name": "01CreateBid",
					"request": {
						"method": "POST",
						"header": [],
						"body": {
							"mode": "raw",
							"raw": "{\n    \"user_id\": \"user-test\",\n    \"auction_id\": \"auction-test\",\n    \"bid_price\": \"20\"\n}",
							"options": {
								"raw": {
									"language": "json"
								}
							}
						},
						"url": {
							"raw": "{{BASE_URL}}/bid",
							"host": [
								"{{BASE_URL}}"
							],
							"path": [
								"bid"
							]
						},
						"description": "# **유저 생성 API**\n\n**user_id**\n\n테스트 용으로 실제 입력하지 않음\n\n**team_id**\n\n**user_email**\n\n사용자 이메일\n\n**user_password**\n\n사용자 비밀번호\n\n**user_nm**\n\n사용자 이름"
					},
					"response": [
						{
							"name": "Success",
							"originalRequest": {
								"method": "POST",
								"header": [],
								"body": {
									"mode": "raw",
									"raw": "{\n    \"user_id\": \"bc4b8207-a580-42c6-a616-a709f7227f89\",\n    \"team_id\": \"46080afe-9074-4669-a913-15b79eff21c5\",\n    \"user_email\": \"kyeongwoo@islab.re.kr\",\n    \"user_password\": \"1234\",\n    \"user_nm\": \"오경우\"\n}",
									"options": {
										"raw": {
											"language": "json"
										}
									}
								},
								"url": {
									"raw": "{{BASE_URL}}/user",
									"host": [
										"{{BASE_URL}}"
									],
									"path": [
										"user"
									]
								}
							},
							"status": "Bad Request",
							"code": 400,
							"_postman_previewlanguage": "json",
							"header": [
								{
									"key": "X-Powered-By",
									"value": "Express"
								},
								{
									"key": "Access-Control-Allow-Origin",
									"value": "*"
								},
								{
									"key": "Content-Type",
									"value": "application/json; charset=utf-8"
								},
								{
									"key": "Content-Length",
									"value": "48"
								},
								{
									"key": "ETag",
									"value": "W/\"30-sXWfG9UjIqaVBfhfWBFAW3rrydg\""
								},
								{
									"key": "Date",
									"value": "Fri, 03 Mar 2023 09:11:58 GMT"
								},
								{
									"key": "Connection",
									"value": "keep-alive"
								},
								{
									"key": "Keep-Alive",
									"value": "timeout=5"
								}
							],
							"cookie": [],
							"body": "{\n    \"status\": 400,\n    \"message\": \"User Email is Invalid\"\n}"
						}
					]
				},
				{
					"name": "02GetBidList",
					"request": {
						"method": "GET",
						"header": [],
						"url": {
							"raw": "{{BASE_URL}}/bid",
							"host": [
								"{{BASE_URL}}"
							],
							"path": [
								"bid"
							]
						},
						"description": "# **유저 전체 목록 조회 API**"
					},
					"response": [
						{
							"name": "Success",
							"originalRequest": {
								"method": "GET",
								"header": [],
								"url": {
									"raw": "{{BASE_URL}}/user",
									"host": [
										"{{BASE_URL}}"
									],
									"path": [
										"user"
									]
								}
							},
							"status": "OK",
							"code": 200,
							"_postman_previewlanguage": "json",
							"header": [
								{
									"key": "X-Powered-By",
									"value": "Express"
								},
								{
									"key": "Access-Control-Allow-Origin",
									"value": "*"
								},
								{
									"key": "Content-Type",
									"value": "application/json; charset=utf-8"
								},
								{
									"key": "Content-Length",
									"value": "1058"
								},
								{
									"key": "ETag",
									"value": "W/\"422-UjtIOMvGinRMcA2I9SfYRlhdlIU\""
								},
								{
									"key": "Date",
									"value": "Fri, 03 Mar 2023 09:14:46 GMT"
								},
								{
									"key": "Connection",
									"value": "keep-alive"
								},
								{
									"key": "Keep-Alive",
									"value": "timeout=5"
								}
							],
							"cookie": [],
							"body": "{\n    \"status\": 200,\n    \"message\": \"success\",\n    \"data\": [\n        {\n            \"user_id\": \"4394ab89-b654-4c8d-8043-3337b497ca4a\",\n            \"team_id\": \"46080afe-9074-4669-a913-15b79eff21c5\",\n            \"user_divide\": \"NORMAL\",\n            \"user_email\": \"hanho@islab.re.kr\",\n            \"user_password\": \"112233\",\n            \"user_nm\": \"정한호\",\n            \"user_usage\": false,\n            \"created_at\": \"2023-03-02T23:50:04.000Z\",\n            \"modified_at\": \"2023-03-02T23:50:04.000Z\"\n        },\n        {\n            \"user_id\": \"e9e13ae0-d4c9-44c3-87f7-46f16378c098\",\n            \"team_id\": \"46080afe-9074-4669-a913-15b79eff21c5\",\n            \"user_divide\": \"NORMAL\",\n            \"user_email\": \"kyeongwoo@islab.re.kr\",\n            \"user_password\": \"$argon2id$v=19$m=65536,t=3,p=4$z08A+6baRPqp0BgahJQKHg$nhtVXjH8+R206KFkXleOiM7gUqMgvChjnTb9Q8ERrDs\",\n            \"user_nm\": \"오경우\",\n            \"user_usage\": true,\n            \"created_at\": \"2023-02-27T22:04:27.000Z\",\n            \"modified_at\": \"2023-02-27T22:04:27.000Z\"\n        },\n        {\n            \"user_id\": \"jaehan\",\n            \"team_id\": \"2\",\n            \"user_divide\": \"NORMAL\",\n            \"user_email\": \"gamil2\",\n            \"user_password\": \"$argon2id$v=19$m=65536,t=3,p=4$OMYS4dUjsnvXSBv3ftW/Iw$SGOdm6ZZWY3b1h1CbGi1HptMTYZuld1DaKsWo4ovvAk\",\n            \"user_nm\": \"jaehan\",\n            \"user_usage\": false,\n            \"created_at\": \"2023-02-27T21:40:52.000Z\",\n            \"modified_at\": \"2023-03-03T00:14:19.000Z\"\n        }\n    ]\n}"
						}
					]
				},
				{
					"name": "03GetBidInfo",
					"request": {
						"method": "GET",
						"header": [],
						"url": {
							"raw": "{{BASE_URL}}/bid/:user_id/:auction_id",
							"host": [
								"{{BASE_URL}}"
							],
							"path": [
								"bid",
								":user_id",
								":auction_id"
							],
							"variable": [
								{
									"key": "user_id",
									"value": "user-test"
								},
								{
									"key": "auction_id",
									"value": "auction-test"
								}
							]
						},
						"description": "# **유저 상세 정보 조회 API**"
					},
					"response": [
						{
							"name": "Success",
							"originalRequest": {
								"method": "GET",
								"header": [],
								"url": {
									"raw": "{{BASE_URL}}/user/:user_id",
									"host": [
										"{{BASE_URL}}"
									],
									"path": [
										"user",
										":user_id"
									],
									"variable": [
										{
											"key": "user_id",
											"value": "4394ab89-b654-4c8d-8043-3337b497ca4a"
										}
									]
								}
							},
							"status": "OK",
							"code": 200,
							"_postman_previewlanguage": "json",
							"header": [
								{
									"key": "X-Powered-By",
									"value": "Express"
								},
								{
									"key": "Access-Control-Allow-Origin",
									"value": "*"
								},
								{
									"key": "Content-Type",
									"value": "application/json; charset=utf-8"
								},
								{
									"key": "Content-Length",
									"value": "344"
								},
								{
									"key": "ETag",
									"value": "W/\"158-cxsKlkLgqVxnbm6EXiRShIzJJ7k\""
								},
								{
									"key": "Date",
									"value": "Fri, 03 Mar 2023 09:16:03 GMT"
								},
								{
									"key": "Connection",
									"value": "keep-alive"
								},
								{
									"key": "Keep-Alive",
									"value": "timeout=5"
								}
							],
							"cookie": [],
							"body": "{\n    \"status\": 200,\n    \"message\": \"success\",\n    \"data\": {\n        \"user_id\": \"4394ab89-b654-4c8d-8043-3337b497ca4a\",\n        \"team_id\": \"46080afe-9074-4669-a913-15b79eff21c5\",\n        \"user_divide\": \"NORMAL\",\n        \"user_email\": \"hanho@islab.re.kr\",\n        \"user_password\": \"112233\",\n        \"user_nm\": \"정한호\",\n        \"user_usage\": false,\n        \"created_at\": \"2023-03-02T23:50:04.000Z\",\n        \"modified_at\": \"2023-03-02T23:50:04.000Z\"\n    }\n}"
						},
						{
							"name": "Failer",
							"originalRequest": {
								"method": "GET",
								"header": [],
								"url": {
									"raw": "{{BASE_URL}}/user/:user_id",
									"host": [
										"{{BASE_URL}}"
									],
									"path": [
										"user",
										":user_id"
									],
									"variable": [
										{
											"key": "user_id",
											"value": "bc4b8207-a580-42c6-a616-a709f7227f89"
										}
									]
								}
							},
							"status": "Bad Request",
							"code": 400,
							"_postman_previewlanguage": "json",
							"header": [
								{
									"key": "X-Powered-By",
									"value": "Express"
								},
								{
									"key": "Access-Control-Allow-Origin",
									"value": "*"
								},
								{
									"key": "Content-Type",
									"value": "application/json; charset=utf-8"
								},
								{
									"key": "Content-Length",
									"value": "172"
								},
								{
									"key": "ETag",
									"value": "W/\"ac-y4I+z8I/yt+V1VB08lP+zuHUdkY\""
								},
								{
									"key": "Date",
									"value": "Fri, 03 Mar 2023 09:15:20 GMT"
								},
								{
									"key": "Connection",
									"value": "keep-alive"
								},
								{
									"key": "Keep-Alive",
									"value": "timeout=5"
								}
							],
							"cookie": [],
							"body": "{\n    \"status\": 400,\n    \"message\": \"Could not find any entity of type \\\"User\\\" matching: {\\n    \\\"where\\\": {\\n        \\\"user_id\\\": \\\"bc4b8207-a580-42c6-a616-a709f7227f89\\\"\\n    }\\n}\"\n}"
						}
					]
				},
				{
					"name": "04UdpateBid",
					"request": {
						"method": "PUT",
						"header": [],
						"body": {
							"mode": "raw",
							"raw": "{\n    \"user_id\": \"user-test\",\n    \"auction_id\": \"auction-test\",\n    \"bid_price\": \"20\",\n    \"is_sold\": true\n}",
							"options": {
								"raw": {
									"language": "json"
								}
							}
						},
						"url": {
							"raw": "{{BASE_URL}}/bid",
							"host": [
								"{{BASE_URL}}"
							],
							"path": [
								"bid"
							]
						},
						"description": "# **유저 정보 수정 API**\n\n**user_id**\n\n**user_password**\n\n**user_nm**\n\n수정할 유저 이름"
					},
					"response": []
				},
				{
					"name": "05DeleteBid",
					"request": {
						"method": "DELETE",
						"header": [],
						"url": {
							"raw": "{{BASE_URL}}/bid/:user_id/:auction_id",
							"host": [
								"{{BASE_URL}}"
							],
							"path": [
								"bid",
								":user_id",
								":auction_id"
							],
							"variable": [
								{
									"key": "user_id",
									"value": "user-test"
								},
								{
									"key": "auction_id",
									"value": "auction-test"
								}
							]
						}
					},
					"response": [
						{
							"name": "Success",
							"originalRequest": {
								"method": "DELETE",
								"header": [],
								"url": {
									"raw": "{{BASE_URL}}/user/:user_id",
									"host": [
										"{{BASE_URL}}"
									],
									"path": [
										"user",
										":user_id"
									],
									"variable": [
										{
											"key": "user_id",
											"value": "bc4b8207-a580-42c6-a616-a709f7227f89"
										}
									]
								}
							},
							"status": "OK",
							"code": 200,
							"_postman_previewlanguage": "json",
							"header": [
								{
									"key": "X-Powered-By",
									"value": "Express"
								},
								{
									"key": "Access-Control-Allow-Origin",
									"value": "*"
								},
								{
									"key": "Content-Type",
									"value": "application/json; charset=utf-8"
								},
								{
									"key": "Content-Length",
									"value": "84"
								},
								{
									"key": "ETag",
									"value": "W/\"54-+bS4GZBTmupnzk0r5DkEx8SZPo0\""
								},
								{
									"key": "Date",
									"value": "Fri, 03 Mar 2023 09:14:19 GMT"
								},
								{
									"key": "Connection",
									"value": "keep-alive"
								},
								{
									"key": "Keep-Alive",
									"value": "timeout=5"
								}
							],
							"cookie": [],
							"body": "{\n    \"status\": 200,\n    \"message\": \"success\",\n    \"data\": {\n        \"generatedMaps\": [],\n        \"raw\": [],\n        \"affected\": 1\n    }\n}"
						},
						{
							"name": "Failer",
							"originalRequest": {
								"method": "DELETE",
								"header": [],
								"url": {
									"raw": "{{BASE_URL}}/user/:user_id",
									"host": [
										"{{BASE_URL}}"
									],
									"path": [
										"user",
										":user_id"
									],
									"variable": [
										{
											"key": "user_id",
											"value": "jaehan2"
										}
									]
								}
							},
							"status": "Bad Request",
							"code": 400,
							"_postman_previewlanguage": "json",
							"header": [
								{
									"key": "X-Powered-By",
									"value": "Express"
								},
								{
									"key": "Access-Control-Allow-Origin",
									"value": "*"
								},
								{
									"key": "Content-Type",
									"value": "application/json; charset=utf-8"
								},
								{
									"key": "Content-Length",
									"value": "143"
								},
								{
									"key": "ETag",
									"value": "W/\"8f-ICnHGSff5c9FxQysAen+ML/LY0Y\""
								},
								{
									"key": "Date",
									"value": "Fri, 03 Mar 2023 09:21:44 GMT"
								},
								{
									"key": "Connection",
									"value": "keep-alive"
								},
								{
									"key": "Keep-Alive",
									"value": "timeout=5"
								}
							],
							"cookie": [],
							"body": "{\n    \"status\": 400,\n    \"message\": \"Could not find any entity of type \\\"User\\\" matching: {\\n    \\\"where\\\": {\\n        \\\"user_id\\\": \\\"jaehan2\\\"\\n    }\\n}\"\n}"
						}
					]
				}
			]
		},
		{
			"name": "04Proposal",
			"item": [
				{
					"name": "01CreateProposal",
					"request": {
						"method": "POST",
						"header": [],
						"body": {
							"mode": "raw",
							"raw": "{\n    \"user_id\": \"user-test\",\n    \"content_id\": \"content-test\",\n    \"proposal_msg\": \"proposal-test-msg\",\n    \"proposal_price\": \"15\"\n}",
							"options": {
								"raw": {
									"language": "json"
								}
							}
						},
						"url": {
							"raw": "{{BASE_URL}}/proposal",
							"host": [
								"{{BASE_URL}}"
							],
							"path": [
								"proposal"
							]
						},
						"description": "# **유저 생성 API**\n\n**user_id**\n\n테스트 용으로 실제 입력하지 않음\n\n**team_id**\n\n**user_email**\n\n사용자 이메일\n\n**user_password**\n\n사용자 비밀번호\n\n**user_nm**\n\n사용자 이름"
					},
					"response": [
						{
							"name": "Success",
							"originalRequest": {
								"method": "POST",
								"header": [],
								"body": {
									"mode": "raw",
									"raw": "{\n    \"user_id\": \"bc4b8207-a580-42c6-a616-a709f7227f89\",\n    \"team_id\": \"46080afe-9074-4669-a913-15b79eff21c5\",\n    \"user_email\": \"kyeongwoo@islab.re.kr\",\n    \"user_password\": \"1234\",\n    \"user_nm\": \"오경우\"\n}",
									"options": {
										"raw": {
											"language": "json"
										}
									}
								},
								"url": {
									"raw": "{{BASE_URL}}/user",
									"host": [
										"{{BASE_URL}}"
									],
									"path": [
										"user"
									]
								}
							},
							"status": "Bad Request",
							"code": 400,
							"_postman_previewlanguage": "json",
							"header": [
								{
									"key": "X-Powered-By",
									"value": "Express"
								},
								{
									"key": "Access-Control-Allow-Origin",
									"value": "*"
								},
								{
									"key": "Content-Type",
									"value": "application/json; charset=utf-8"
								},
								{
									"key": "Content-Length",
									"value": "48"
								},
								{
									"key": "ETag",
									"value": "W/\"30-sXWfG9UjIqaVBfhfWBFAW3rrydg\""
								},
								{
									"key": "Date",
									"value": "Fri, 03 Mar 2023 09:11:58 GMT"
								},
								{
									"key": "Connection",
									"value": "keep-alive"
								},
								{
									"key": "Keep-Alive",
									"value": "timeout=5"
								}
							],
							"cookie": [],
							"body": "{\n    \"status\": 400,\n    \"message\": \"User Email is Invalid\"\n}"
						}
					]
				},
				{
					"name": "02GetProposalList",
					"request": {
						"method": "GET",
						"header": [],
						"url": {
							"raw": "{{BASE_URL}}/proposal",
							"host": [
								"{{BASE_URL}}"
							],
							"path": [
								"proposal"
							]
						},
						"description": "# **유저 전체 목록 조회 API**"
					},
					"response": [
						{
							"name": "Success",
							"originalRequest": {
								"method": "GET",
								"header": [],
								"url": {
									"raw": "{{BASE_URL}}/user",
									"host": [
										"{{BASE_URL}}"
									],
									"path": [
										"user"
									]
								}
							},
							"status": "OK",
							"code": 200,
							"_postman_previewlanguage": "json",
							"header": [
								{
									"key": "X-Powered-By",
									"value": "Express"
								},
								{
									"key": "Access-Control-Allow-Origin",
									"value": "*"
								},
								{
									"key": "Content-Type",
									"value": "application/json; charset=utf-8"
								},
								{
									"key": "Content-Length",
									"value": "1058"
								},
								{
									"key": "ETag",
									"value": "W/\"422-UjtIOMvGinRMcA2I9SfYRlhdlIU\""
								},
								{
									"key": "Date",
									"value": "Fri, 03 Mar 2023 09:14:46 GMT"
								},
								{
									"key": "Connection",
									"value": "keep-alive"
								},
								{
									"key": "Keep-Alive",
									"value": "timeout=5"
								}
							],
							"cookie": [],
							"body": "{\n    \"status\": 200,\n    \"message\": \"success\",\n    \"data\": [\n        {\n            \"user_id\": \"4394ab89-b654-4c8d-8043-3337b497ca4a\",\n            \"team_id\": \"46080afe-9074-4669-a913-15b79eff21c5\",\n            \"user_divide\": \"NORMAL\",\n            \"user_email\": \"hanho@islab.re.kr\",\n            \"user_password\": \"112233\",\n            \"user_nm\": \"정한호\",\n            \"user_usage\": false,\n            \"created_at\": \"2023-03-02T23:50:04.000Z\",\n            \"modified_at\": \"2023-03-02T23:50:04.000Z\"\n        },\n        {\n            \"user_id\": \"e9e13ae0-d4c9-44c3-87f7-46f16378c098\",\n            \"team_id\": \"46080afe-9074-4669-a913-15b79eff21c5\",\n            \"user_divide\": \"NORMAL\",\n            \"user_email\": \"kyeongwoo@islab.re.kr\",\n            \"user_password\": \"$argon2id$v=19$m=65536,t=3,p=4$z08A+6baRPqp0BgahJQKHg$nhtVXjH8+R206KFkXleOiM7gUqMgvChjnTb9Q8ERrDs\",\n            \"user_nm\": \"오경우\",\n            \"user_usage\": true,\n            \"created_at\": \"2023-02-27T22:04:27.000Z\",\n            \"modified_at\": \"2023-02-27T22:04:27.000Z\"\n        },\n        {\n            \"user_id\": \"jaehan\",\n            \"team_id\": \"2\",\n            \"user_divide\": \"NORMAL\",\n            \"user_email\": \"gamil2\",\n            \"user_password\": \"$argon2id$v=19$m=65536,t=3,p=4$OMYS4dUjsnvXSBv3ftW/Iw$SGOdm6ZZWY3b1h1CbGi1HptMTYZuld1DaKsWo4ovvAk\",\n            \"user_nm\": \"jaehan\",\n            \"user_usage\": false,\n            \"created_at\": \"2023-02-27T21:40:52.000Z\",\n            \"modified_at\": \"2023-03-03T00:14:19.000Z\"\n        }\n    ]\n}"
						}
					]
				},
				{
					"name": "03GetProposalnfo",
					"request": {
						"method": "GET",
						"header": [],
						"url": {
							"raw": "{{BASE_URL}}/proposal/:user_id/:content_id",
							"host": [
								"{{BASE_URL}}"
							],
							"path": [
								"proposal",
								":user_id",
								":content_id"
							],
							"variable": [
								{
									"key": "user_id",
									"value": null
								},
								{
									"key": "content_id",
									"value": null
								}
							]
						},
						"description": "# **유저 상세 정보 조회 API**"
					},
					"response": [
						{
							"name": "Success",
							"originalRequest": {
								"method": "GET",
								"header": [],
								"url": {
									"raw": "{{BASE_URL}}/user/:user_id",
									"host": [
										"{{BASE_URL}}"
									],
									"path": [
										"user",
										":user_id"
									],
									"variable": [
										{
											"key": "user_id",
											"value": "4394ab89-b654-4c8d-8043-3337b497ca4a"
										}
									]
								}
							},
							"status": "OK",
							"code": 200,
							"_postman_previewlanguage": "json",
							"header": [
								{
									"key": "X-Powered-By",
									"value": "Express"
								},
								{
									"key": "Access-Control-Allow-Origin",
									"value": "*"
								},
								{
									"key": "Content-Type",
									"value": "application/json; charset=utf-8"
								},
								{
									"key": "Content-Length",
									"value": "344"
								},
								{
									"key": "ETag",
									"value": "W/\"158-cxsKlkLgqVxnbm6EXiRShIzJJ7k\""
								},
								{
									"key": "Date",
									"value": "Fri, 03 Mar 2023 09:16:03 GMT"
								},
								{
									"key": "Connection",
									"value": "keep-alive"
								},
								{
									"key": "Keep-Alive",
									"value": "timeout=5"
								}
							],
							"cookie": [],
							"body": "{\n    \"status\": 200,\n    \"message\": \"success\",\n    \"data\": {\n        \"user_id\": \"4394ab89-b654-4c8d-8043-3337b497ca4a\",\n        \"team_id\": \"46080afe-9074-4669-a913-15b79eff21c5\",\n        \"user_divide\": \"NORMAL\",\n        \"user_email\": \"hanho@islab.re.kr\",\n        \"user_password\": \"112233\",\n        \"user_nm\": \"정한호\",\n        \"user_usage\": false,\n        \"created_at\": \"2023-03-02T23:50:04.000Z\",\n        \"modified_at\": \"2023-03-02T23:50:04.000Z\"\n    }\n}"
						},
						{
							"name": "Failer",
							"originalRequest": {
								"method": "GET",
								"header": [],
								"url": {
									"raw": "{{BASE_URL}}/user/:user_id",
									"host": [
										"{{BASE_URL}}"
									],
									"path": [
										"user",
										":user_id"
									],
									"variable": [
										{
											"key": "user_id",
											"value": "bc4b8207-a580-42c6-a616-a709f7227f89"
										}
									]
								}
							},
							"status": "Bad Request",
							"code": 400,
							"_postman_previewlanguage": "json",
							"header": [
								{
									"key": "X-Powered-By",
									"value": "Express"
								},
								{
									"key": "Access-Control-Allow-Origin",
									"value": "*"
								},
								{
									"key": "Content-Type",
									"value": "application/json; charset=utf-8"
								},
								{
									"key": "Content-Length",
									"value": "172"
								},
								{
									"key": "ETag",
									"value": "W/\"ac-y4I+z8I/yt+V1VB08lP+zuHUdkY\""
								},
								{
									"key": "Date",
									"value": "Fri, 03 Mar 2023 09:15:20 GMT"
								},
								{
									"key": "Connection",
									"value": "keep-alive"
								},
								{
									"key": "Keep-Alive",
									"value": "timeout=5"
								}
							],
							"cookie": [],
							"body": "{\n    \"status\": 400,\n    \"message\": \"Could not find any entity of type \\\"User\\\" matching: {\\n    \\\"where\\\": {\\n        \\\"user_id\\\": \\\"bc4b8207-a580-42c6-a616-a709f7227f89\\\"\\n    }\\n}\"\n}"
						}
					]
				},
				{
					"name": "04UdpateProposal",
					"request": {
						"method": "PUT",
						"header": [],
						"body": {
							"mode": "raw",
							"raw": "{\n    \"user_id\": \"user-test\",\n    \"content_id\": \"content-test\",\n    \"proposal_msg\": \"proposal-test-msg\",\n    \"proposal_price\": \"15\",\n    \"is_accept\": true\n}",
							"options": {
								"raw": {
									"language": "json"
								}
							}
						},
						"url": {
							"raw": "{{BASE_URL}}/proposal",
							"host": [
								"{{BASE_URL}}"
							],
							"path": [
								"proposal"
							]
						},
						"description": "# **유저 정보 수정 API**\n\n**user_id**\n\n**user_password**\n\n**user_nm**\n\n수정할 유저 이름"
					},
					"response": []
				},
				{
					"name": "05DeleteProposal",
					"request": {
						"method": "DELETE",
						"header": [],
						"url": {
							"raw": "{{BASE_URL}}/proposal/:proposal_id",
							"host": [
								"{{BASE_URL}}"
							],
							"path": [
								"proposal",
								":proposal_id"
							],
							"variable": [
								{
									"key": "proposal_id",
									"value": null
								}
							]
						}
					},
					"response": [
						{
							"name": "Success",
							"originalRequest": {
								"method": "DELETE",
								"header": [],
								"url": {
									"raw": "{{BASE_URL}}/user/:user_id",
									"host": [
										"{{BASE_URL}}"
									],
									"path": [
										"user",
										":user_id"
									],
									"variable": [
										{
											"key": "user_id",
											"value": "bc4b8207-a580-42c6-a616-a709f7227f89"
										}
									]
								}
							},
							"status": "OK",
							"code": 200,
							"_postman_previewlanguage": "json",
							"header": [
								{
									"key": "X-Powered-By",
									"value": "Express"
								},
								{
									"key": "Access-Control-Allow-Origin",
									"value": "*"
								},
								{
									"key": "Content-Type",
									"value": "application/json; charset=utf-8"
								},
								{
									"key": "Content-Length",
									"value": "84"
								},
								{
									"key": "ETag",
									"value": "W/\"54-+bS4GZBTmupnzk0r5DkEx8SZPo0\""
								},
								{
									"key": "Date",
									"value": "Fri, 03 Mar 2023 09:14:19 GMT"
								},
								{
									"key": "Connection",
									"value": "keep-alive"
								},
								{
									"key": "Keep-Alive",
									"value": "timeout=5"
								}
							],
							"cookie": [],
							"body": "{\n    \"status\": 200,\n    \"message\": \"success\",\n    \"data\": {\n        \"generatedMaps\": [],\n        \"raw\": [],\n        \"affected\": 1\n    }\n}"
						},
						{
							"name": "Failer",
							"originalRequest": {
								"method": "DELETE",
								"header": [],
								"url": {
									"raw": "{{BASE_URL}}/user/:user_id",
									"host": [
										"{{BASE_URL}}"
									],
									"path": [
										"user",
										":user_id"
									],
									"variable": [
										{
											"key": "user_id",
											"value": "jaehan2"
										}
									]
								}
							},
							"status": "Bad Request",
							"code": 400,
							"_postman_previewlanguage": "json",
							"header": [
								{
									"key": "X-Powered-By",
									"value": "Express"
								},
								{
									"key": "Access-Control-Allow-Origin",
									"value": "*"
								},
								{
									"key": "Content-Type",
									"value": "application/json; charset=utf-8"
								},
								{
									"key": "Content-Length",
									"value": "143"
								},
								{
									"key": "ETag",
									"value": "W/\"8f-ICnHGSff5c9FxQysAen+ML/LY0Y\""
								},
								{
									"key": "Date",
									"value": "Fri, 03 Mar 2023 09:21:44 GMT"
								},
								{
									"key": "Connection",
									"value": "keep-alive"
								},
								{
									"key": "Keep-Alive",
									"value": "timeout=5"
								}
							],
							"cookie": [],
							"body": "{\n    \"status\": 400,\n    \"message\": \"Could not find any entity of type \\\"User\\\" matching: {\\n    \\\"where\\\": {\\n        \\\"user_id\\\": \\\"jaehan2\\\"\\n    }\\n}\"\n}"
						}
					]
				}
			]
		}
	]
}