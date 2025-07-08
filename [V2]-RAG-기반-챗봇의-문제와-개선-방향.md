<h2>1. 문제 정의</h2>
<p>현재 프로젝트는 ChromaDB 기반의 RAG(Retrieval-Augmented Generation)를 활용하여,</p>
<p>사용자의 입력(자연어 질문)에 가장 적절한 모임 정보를 추천하는 챗봇을 구성하고 있다.</p>
<p>하지만 다음과 같은 한계로 인해, <strong>추천 정확도와 사용자 만족도 모두 낮은 현상</strong>이 발생하고 있다:</p>
<ul>
<li>문서 수가 매우 적음 (<code>group-info</code> collection 기준)</li>
<li>표현 방식이 제한적이고 유사 표현(예: 풋살 ↔ 축구)이 반영되지 않음</li>
<li>사용자의 쿼리와 문서 간 <strong>의미 기반 매칭 실패</strong></li>
<li>RAG 추천 결과가 <strong>맥락과 어긋나거나 부정확한 경우 다수 발생</strong></li>
</ul>
<blockquote>
<p>예시</p>
<p>사용자 쿼리: <code>조용한 분위기의 독서 모임</code></p>
<p>추천 결과: <code>액티브한 취미 동호회</code> (유사도 낮음)</p>
</blockquote>
<hr>
<h2>2. 근본 원인</h2>
<ul>
<li>📉 <strong>문서 집합이 희소</strong>하여 쿼리를 처리할 때 의미적으로 유사한 정보를 찾기 어려움</li>
<li>🔤 문서 내 표현이 고정적(템플릿 기반)이라 다양한 쿼리에 대응 불가</li>
<li>🔎 쿼리와 문서 사이 유사도를 계산하는 임베딩 모델이 의미 매칭에 제한적</li>
<li>⚙️ 검색 이후 결과에 대한 <strong>후처리(정렬, 점수 필터링)</strong> 로직 부족</li>
</ul>
<hr>
<h2>3. 개선 목표</h2>
<p>RAG의 핵심 요소를 보완하여:</p>
<ul>
<li>보다 정밀한 검색 결과 제공</li>
<li>다양한 표현을 이해하고 추천 가능</li>
<li>사용자 질문의 의미를 정확히 반영한 응답 생성</li>
</ul>
<hr>
<h2>4. 개선 방향</h2>
<h3>📌 1) Synthetic Document 생성</h3>
<ul>
<li>LLM을 활용하여 기존 모임 정보를 바탕으로 <strong>풍부한 자연어 설명, 유사 표현, 동의어, 후기 스타일 문서 생성</strong></li>
<li>새로운 collection(<code>group-synthetic</code>)에 저장하여 검색 대상 확장</li>
</ul>
<h3>📌 2) Hybrid Retrieval 구조 도입</h3>
<ul>
<li>기존 벡터 검색(Dense, 의미 기반) 외에 **키워드 기반 검색(Sparse, 단어 일치)**도 병행</li>
<li>의미 검색 + 키워드 검색 결과를 **결합(hybrid)**하여 더 정밀한 후보군 확보</li>
</ul>
<h3>📌 3) Reranking 단계 추가</h3>
<ul>
<li>Hybrid 검색 결과를 LLM 또는 점수 기반으로 다시 정렬하여 <strong>가장 적절한 결과를 최상단에 배치</strong></li>
<li>사용자 쿼리와 문서 간 의미 일치 여부를 기준으로 <strong>순위 재조정</strong></li>
</ul>
<hr>
<h2>5. 기대 효과</h2>

개선 전 | 개선 후
-- | --
쿼리에 대한 엉뚱한 추천 | 쿼리 의미에 부합하는 정확한 추천
표현 다양성 부족 | 유사어, 표현 풍부함
유저 만족도 낮음 | 컨텍스트가 살아있는 추천 및 설명 제공
단순 검색 | 다단계 필터링 및 정렬로 고정밀 검색


<hr>
<h2>6. 다음 단계</h2>
<ol>
<li><code>group-synthetic</code> collection 생성 및 문서 생성 파이프라인 구축</li>
<li>hybrid 검색 로직 구성 (<code>vector_searcher.py</code> 개선)</li>
<li>reranking 모듈 작성 (LLM 기반 or scoring 기반)</li>
<li>통합 성능 비교 (top-1 정확도 등으로 성능 향상 측정)</li>
</ol>
<!-- notionvc: 1a1d8212-0a9b-4676-84f3-6c451a2f29a3 -->