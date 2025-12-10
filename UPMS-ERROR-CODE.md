# 에러 코드 정의

## Common 에러

| HTTP Status | Code | Enum 이름 | 메시지 |
|-------------|------|-----------|--------|
| 500 | COMMON-0001 | _INTERNAL_SERVER_ERROR | 예상하지 않은 오류입니다. 관리자에게 문의해주세요. |
| 400 | COMMON-400 | _BAD_REQUEST | 잘못된 요청입니다. |
| 401 | COMMON-401 | _UNAUTHORIZED | 인증이 필요합니다. |
| 403 | COMMON-403 | _FORBIDDEN | 허용되지 않는 요청입니다. |

## JWT 에러

| HTTP Status | Code | Enum 이름 | 메시지 |
|-------------|------|-----------|--------|
| 401 | JWT-0001 | JWT_ACCESS_TOKEN_EXPIRED | 만료된 Access Token 입니다. |
| 401 | JWT-0002 | JWT_REFRESH_TOKEN_EXPIRED | 만료된 Refresh Token 입니다. |
| 401 | JWT-0003 | JWT_TOKEN_NOT_RECEIVED | JWT Token이 전달되지 않았습니다. |
| 401 | JWT-0004 | JWT_TOKEN_OUT_OF_FORM | JWT Token의 형식이 올바르지 않습니다. |

## Auth 에러

| HTTP Status | Code | Enum 이름 | 메시지 |
|-------------|------|-----------|--------|
| 401 | AUTH-0001 | LOGOUT_USER | 로그아웃한 사용자의 요청입니다. |
| 403 | AUTH-0002 | USER_LACK_PERMISSION | 해당 작업에 대한 권한이 없습니다. |

## Challenger 에러

| HTTP Status | Code | Enum 이름 | 메시지 |
|-------------|------|-----------|--------|
| 400 | CHALLENGER-0001 | CHALLENGER_BAD_QUERY | 챌린저 조회 조건이 올바르지 않습니다. |
| 404 | CHALLENGER-0002 | CHALLENGER_NOT_FOUND | 요청한 챌린저를 찾을 수 없습니다. |
| 404 | CHALLENGER-0003 | CHALLENGER_UMSB_ID_NOT_FOUND | 해당 UMSB ID의 챌린저를 찾을 수 없습니다. |
| 401 | CHALLENGER-0004 | CHALLENGER_INVALID_CREDENTIALS | 학번 또는 비밀번호가 일치하지 않습니다. |
| 400 | CHALLENGER-0005 | CHALLENGER_PREV_PASSWORD_INCORRECT | 현재 비밀번호가 일치하지 않습니다. |

## School 에러

| HTTP Status | Code | Enum 이름 | 메시지 |
|-------------|------|-----------|--------|
| 404 | SCHOOL-0001 | SCHOOL_NOT_FOUND | 학교를 찾을 수 없습니다. |

## Chapter 에러

| HTTP Status | Code | Enum 이름 | 메시지 |
|-------------|------|-----------|--------|
| 404 | CHAPTER-0001 | CHAPTER_NOT_FOUND | 지부가 존재하지 않습니다. |
| 404 | CHAPTER-0002 | CHAPTER_FOR_CHALLENGER_NOT_FOUND | 해당 챌린저의 지부 정보를 찾을 수 없습니다. |
| 404 | CHAPTER-0003 | CHAPTER_SCHOOL_NOT_FOUND | 지부에 소속된 학교를 찾을 수 없습니다. |

## Chapter Admin 에러

| HTTP Status | Code | Enum 이름 | 메시지 |
|-------------|------|-----------|--------|
| 404 | CHAPTER-ADMIN-0001 | CHAPTER_ADMIN_NOT_FOUND | 지부 운영진을 찾을 수 없습니다. |
| 404 | CHAPTER-ADMIN-0002 | CHAPTER_LEADER_NOT_FOUND | 회장이 존재하지 않습니다. |
| 404 | CHAPTER-ADMIN-0003 | CHAPTER_VICE_LEADER_NOT_FOUND | 부회장이 존재하지 않습니다. |

## Project 에러

| HTTP Status | Code | Enum 이름 | 메시지 |
|-------------|------|-----------|--------|
| 404 | PROJECT-0001 | PROJECT_NOT_FOUND | 프로젝트가 존재하지 않습니다. |
| 404 | PROJECT-0002 | PROJECT_PRODUCT_OWNER_NOT_FOUND | Product Owner가 존재하지 않습니다. |
| 404 | PROJECT-0003 | PROJECT_CHAPTER_NOT_FOUND | 프로젝트가 속한 지부가 존재하지 않습니다. |
| 404 | PROJECT-0004 | PROJECT_MEMBER_NOT_FOUND | 프로젝트 멤버가 존재하지 않습니다. |
| 404 | PROJECT-0005 | PROJECT_TO_NOT_FOUND | 프로젝트 TO에 대한 정보를 찾을 수 없습니다. |
| 403 | PROJECT-0006 | PROJECT_EDIT_NOT_ALLOWED | 프로젝트 수정은 Product Owner만 가능합니다. |
| 403 | PROJECT-0007 | PROJECT_CREATE_NOT_ALLOWED | 프로젝트 생성은 지부 내 Plan 챌린저 또는 운영진만 가능합니다. |
| 404 | PROJECT-0008 | PROJECT_NOT_IN_CHAPTER | 프로젝트가 해당 지부에 속하지 않습니다. |

## Project Application 에러

| HTTP Status | Code | Enum 이름 | 메시지 |
|-------------|------|-----------|--------|
| 404 | PROJECT-APPLICATION-0001 | PROJECT_APPLICATION_FORM_NOT_FOUND | 프로젝트 지원 폼을 찾을 수 없습니다. |
| 404 | PROJECT-APPLICATION-0002 | PROJECT_APPLICATION_NOT_FOUND | 프로젝트 지원서를 찾을 수 없습니다. |
| 404 | PROJECT-APPLICATION-0003 | PROJECT_APPLICATION_RESPONSE_NOT_FOUND | 프로젝트 지원서의 응답을 찾을 수 없습니다. |
| 404 | PROJECT-APPLICATION-0004 | PROJECT_APPLICATION_APPLICANT_NOT_FOUND | 지원자를 찾을 수 없습니다. |
| 404 | PROJECT-APPLICATION-0005 | APPLICATION_FORM_QUESTION_NOT_FOUND | 프로젝트 지원 폼의 질문을 찾을 수 없습니다. |
| 400 | PROJECT-APPLICATION-0006 | APPLICATION_PROJECT_TO_FULL | 지원하는 프로젝트의 TO 여석이 존재하지 않습니다. |
| 409 | PROJECT-APPLICATION-0007 | ALREADY_PROJECT_MEMBER | 이미 프로젝트의 멤버로 속해있습니다. |
| 400 | PROJECT-APPLICATION-0008 | PROJECT_APPLICATION_SAME_STATUS_UPDATE | 지원서의 변경 전 상태와 변경하고자 하는 상태가 동일합니다. |
| 400 | PROJECT-APPLICATION-0009 | PROJECT_APPLICATION_STATUS_NOT_PENDING | 합/불 처리 이후에는 지원서 상태 변경이 불가능합니다. 운영진에게 문의해주세요. |
| 400 | PROJECT-APPLICATION-0010 | PROJECT_APPLICATION_STATUS_CHANGE_MATCHING_ROUND_NOT_ENDED | 합/불 처리는 지원서가 제출된 매칭 차수가 종료된 이후에 가능합니다. |
| 400 | PROJECT-APPLICATION-0011 | PROJECT_APPLICATION_STATUS_CHANGE_ALREADY_MEMBER | 이미 프로젝트 멤버인 사용자의 지원서를 합격 처리할 수 없습니다. |
| 400 | PROJECT-APPLICATION-0012 | PA_STAT_CHANGE_WAS_NOT_MEMBER | 프로젝트에 합격했던 지원자가 프로젝트의 멤버가 아닙니다. UPMS 운영진에게 문의해주세요. |
| 403 | PROJECT-APPLICATION-0013 | PA_STAT_CHANGE_NO_PERMISSION | 지원서의 상태를 변경할 권힌이 없습니다. |
| 409 | PROJECT-APPLICATION-0014 | PA_ALREADY_APPLIED | 동일한 매칭 차수 내에 중복 지원은 불가능합니다. 기존 지원서를 삭제 후 다시 시도해주세요. |
| 400 | PROJECT-APPLICATION-0015 | PA_CANNOT_EXCEED_TO_COUNT | 프로젝트의 TO 여셕이 존재하지 않습니다. |
| 403 | PROJECT-APPLICATION-0016 | PA_REJECT_NEED_MIN_SELECTION | 디자인 파트 지원자가 2명 이상일 때는 최소 1명을 선택해야 거절할 수 있습니다. |
| 403 | PROJECT-APPLICATION-0017 | PA_REJECT_NEED_HALF_SELECTION | 지원자 수가 TO보다 많을 때는 TO의 50% 이상을 합격시킨 후에 불합격 처리를 할 수 있습니다. |
| 403 | PROJECT-APPLICATION-0018 | PA_REJECT_NEED_QUARTER_SELECTION | 지원자 수가 TO의 50%를 초과할 때는 TO의 25% 이상을 합격시킨 후에 불합격 처리를 할 수 있습니다. |
| 403 | PROJECT-APPLICATION-0019 | PA_DELETE_AFTER_MATCHING_ROUND_END_NOT_ALLOWED | 지원서 철회는 제출된 매칭 차수가 끝나기 전에만 가능합니다. |

## Matching Round 에러

| HTTP Status | Code | Enum 이름 | 메시지 |
|-------------|------|-----------|--------|
| 404 | MATCHING-ROUND-0001 | MATCHING_ROUND_NOT_FOUND | 매칭 차수가 존재하지 않습니다. |
| 404 | MATCHING-ROUND-0002 | MATCHING_ROUND_NOT_AVAILABLE_FOR_CHAPTER | 지부 내에 진행 중인 매칭 차수가 존재하지 않습니다. |
| 400 | MATCHING-ROUND-0003 | MATCHING_ROUND_INVALID_SCHEDULE | 매칭 차수의 일정이 올바르지 않습니다. |
| 409 | MATCHING-ROUND-0004 | MATCHING_ROUND_PERIOD_OVERLAP | 매칭 차수는 서로 겹칠 수 없습니다. |

## Infra (File) 에러

| HTTP Status | Code | Enum 이름 | 메시지 |
|-------------|------|-----------|--------|
| 404 | INFRA-0001 | FILE_NOT_FOUND | 파일이 존재하지 않습니다. |
| 400 | INFRA-0002 | FILE_NOT_UPLOADED | 아직 파일이 업로드되지 않았습니다. |
