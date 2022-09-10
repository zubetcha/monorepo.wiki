<br>

## 메인 페이지

- path: /
- 메인 페이지 접근 시 `/post`로 리다이렉트

<br>

## 전체 포스트 페이지

- path: /post
- 전체 포스트를 최신순으로 
- 카테고리 드롭다운 선택 시 쿼리 스트링
  - path: /post?`category=<선택한 카테고리>`
- 날짜순 드롭다운 선택 시 쿼리 스트링
  - path: /post?sort=`latest` or `oldest`

<br>

## 카테고리 페이지

- path: /post/<카테고리 이름>
- 카테고리별 페이지에는 날짜순 드롭다운만
  - 날짜순 드롭다운 선택 시 쿼리 스트링
    - path: /post/<카테고리 이름>?sort=`latest` or `oldest`

<br>

## 어바웃 페이지

- path: /about

<br>

## 태그 페이지
- path: /tag
- 포스트에 사용된 모든 태그를 보여주는 페이지
- 당장 필요하지는 않을 듯! 후순위로 두고 태그가 많아지면 작업 시작

<br>