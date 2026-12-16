---
project_id: "tax-filing"
title: "부가세·종합소득세 신고 시스템 고도화"
company: "리드넘버"
summary: "홈택스·배달앱 매출 수집과 데이터 검증을 자동화해 신고 준비 기간을 4주에서 1주로 단축했습니다."
period: "2024.01 ~ 2024.05"
stack: ["Java 8", "Spring Boot 2.1", "Spring Batch", "MyBatis", "MySQL", "KT Cloud"]
permalink: "/2024/04/13/tax-filing-system-retrospective.html"
---

신고 시즌에는 매출 자료를 여러 곳에서 가져오고 신고에 사용할 수 있도록 검증하는 작업이 집중됐습니다. 세무사와 세금 실무팀이 사용하는 신고 준비 과정을 자동화했습니다.

## 내가 한 일

1. 홈택스와 배달앱 API를 연동해 매출 데이터를 자동으로 수집했습니다.
2. Spring Batch로 수집 자료를 검증하고, 신고 과정에서 사용할 수 있도록 전처리를 자동화했습니다.

## 결과

신고 준비 기간이 4주에서 1주로 줄었습니다. 기존 대비 75% 단축입니다.
