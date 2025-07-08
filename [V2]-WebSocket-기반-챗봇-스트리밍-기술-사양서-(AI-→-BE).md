<h2>📌 개요</h2>
<p>AI 서버는 WebSocket을 통해 백엔드로 챗봇 응답을 <strong>토큰 단위로 실시간 스트리밍</strong> 방식으로 전송합니다.</p>
<p>이를 통해 응답 지연을 최소화하고, 프론트엔드에서는 타이핑 효과 등 자연스러운 UX를 제공합니다.</p>
<hr>
<h2>🧩 시스템 구성</h2>
<pre><code>[Frontend]
    ↑ ↓ (SSE)
 [Backend]
    ↑ ↓ (WebSocket)
  [AI Server]

</code></pre>
<ul>
<li><strong>AI 서버:</strong> WebSocket 서버 (FastAPI 기반)</li>
<li><strong>백엔드 서버:</strong> WebSocket 클라이언트 역할, 프론트와 통신</li>
<li><strong>프론트엔드:</strong> 백엔드와 SSE로 연결됨 (AI 서버 직접 접근 ❌)</li>
</ul>
<hr>
<h2>🔁 메시지 흐름</h2>
<ol>
<li>백엔드 → AI 서버: WebSocket 연결 요청 (헤더에 <code>X-session-ID</code> 포함)</li>
<li>AI 서버:
<ul>
<li>질문 또는 추천 설명을 스트리밍으로 전송 (<code>question</code>, <code>reason</code>)</li>
<li>선택지(<code>options</code>) 또는 추천 ID(<code>groupId</code>)는 <strong>한 번에 전송</strong></li>
</ul>
</li>
<li>오류 발생 시 <code>error</code> 메시지 또는 연결 종료 처리</li>
</ol>
<hr>
<h2>📦 메시지 포맷</h2>
<pre><code class="language-json">{
  &quot;code&quot;: 200,
  &quot;message&quot;: &quot;요청이 성공적으로 처리되었습니다.&quot;,
  &quot;data&quot;: {
    &quot;question&quot;: &quot;모임&quot;,
    &quot;options&quot;: null
  }
}
</code></pre>
<pre><code class="language-json">{
  &quot;code&quot;: 200,
  &quot;message&quot;: &quot;요청이 성공적으로 처리되었습니다.&quot;,
  &quot;data&quot;: {
    &quot;question&quot;: null,
    &quot;options&quot;: [
      &quot;활기차고 활동적인 분위기&quot;,
      &quot;편안하고 조용한 분위기&quot;,
      &quot;새로운 사람들과 교류하는 분위기&quot;,
      &quot;심도 있는 대화가 가능한 분위기&quot;
    ]
  }
}
</code></pre>
<pre><code class="language-json">{
  &quot;code&quot;: 200,
  &quot;message&quot;: &quot;요청이 성공적으로 처리되었습니다.&quot;,
  &quot;data&quot;: {
    &quot;groupId&quot;: 1,
    &quot;reason&quot;: &quot;스터디가&quot;
  }
}
</code></pre>
<hr>
<h2>🔒 인증 및 세션</h2>
<ul>
<li>WebSocket 연결 시 <code>X-session-ID</code> 헤더로 세션 식별</li>
<li>메시지 내에는 <code>sessionId</code>를 포함하지 않음</li>
<li>다중 사용자 동시 처리 지원 (비동기 WebSocket 연결 관리)</li>
<li>메시지 순서는 단일 WebSocket 스트림으로 보장됨</li>
</ul>
<hr>
<h2>⏱️ Ping / Pong 설정</h2>

항목 | 값
-- | --
Ping 주기 | 30초
Pong 타임아웃 | 60초
실패 시 | 연결 종료 및 로그 기록, 백엔드 재연결 시도 유도


<hr>
<h2>🧪 예시 시퀀스</h2>
<pre><code class="language-json">{ &quot;code&quot;: 200, &quot;message&quot;: &quot;요청이 성공적으로 처리되었습니다.&quot;, &quot;data&quot;: { &quot;question&quot;: &quot;모임&quot;, &quot;options&quot;: null } }
{ &quot;code&quot;: 200, &quot;message&quot;: &quot;요청이 성공적으로 처리되었습니다.&quot;, &quot;data&quot;: { &quot;question&quot;: &quot;참여&quot;, &quot;options&quot;: null } }
{ &quot;code&quot;: 200, &quot;message&quot;: &quot;요청이 성공적으로 처리되었습니다.&quot;, &quot;data&quot;: { &quot;question&quot;: null, &quot;options&quot;: [ &quot;A&quot;, &quot;B&quot;, &quot;C&quot;, &quot;D&quot; ] } }

</code></pre>
<hr>
<h2>⚙️ 기술 스택</h2>
<ul>
<li><strong>WebSocket 서버:</strong> FastAPI + WebSocket</li>
<li><strong>비동기 처리:</strong> <code>asyncio</code></li>
<li><strong>런타임:</strong> <code>uvicorn</code></li>
</ul>
<hr>
<h2>✅ 향후 작업</h2>
<ul>
<li>메시지 서명 / 보안 여부 검토</li>
<li>세션 누락 대비 재연결 로직 (백엔드 책임)</li>
<li>토큰 누락, 순서 오류 등 예외 흐름에 대한 핸들링 추가</li>
</ul>
<!-- notionvc: 99636f30-5945-48aa-b5f2-338aad7df8da -->