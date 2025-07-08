# LLM 응답 스트리밍 방식 비교 보고서: HLS vs HTTP Streaming (SSE)

## 📝 개요

본 문서는 대화형 LLM 기반 챗봇의 응답을 스트리밍 방식으로 전달하기 위한 기술적 선택지로서, **HLS(HTTP Live Streaming)**와 **HTTP Streaming(Server-Sent Events, SSE)**의 구조, 장단점, 그리고 구현 예시를 비교 분석한다.

> 사용 시나리오:
> 
> 
> **AI 서버(Python)**가 **백엔드(Spring Boot)**로 응답을 전달하고, 백엔드는 이를 다시 프론트엔드로 중계하는 구조.
> 

---

## ⚙️ 기술 개요

| 항목 | HLS (HTTP Live Streaming) | HTTP Streaming (SSE) |
| --- | --- | --- |
| 목적 | 주로 영상 스트리밍용 | 텍스트 기반 실시간 스트리밍 |
| 프로토콜 | HTTP 기반 세그먼트 전송 | HTTP Keep-Alive 텍스트 전송 |
| 지연 시간 | 높음 (3초~10초 이상) | 낮음 (수백 ms) |
| 주 사용 사례 | 동영상 스트리밍 플랫폼 | 실시간 채팅, AI 응답 전송 등 |
| 브라우저 지원 | video.js 등 필요 | 기본 지원 (EventSource) |
| 구현 난이도 | 높음 (ffmpeg 등 필요) | 낮음 (FastAPI 등으로 간단 구현) |

---

## ✅ 사용 목적에 따른 비교

| 기준 | HLS | SSE |
| --- | --- | --- |
| LLM 응답 실시간 전송 | ❌ 과도함 | ✅ 최적 |
| 텍스트 위주 데이터 | ❌ 부적합 | ✅ 적합 |
| 서버 자원 효율 | ❌ 비효율적 (인코딩 필요) | ✅ 효율적 |
| 구현 복잡도 | ❌ 복잡 | ✅ 단순 |
| 프론트 통합 용이성 | ❌ 별도 플레이어 필요 | ✅ 기본 EventSource로 처리 |

---

## 💬 구현 예시

### 🔸 HLS (비추천)

**1. AI 서버 (ffmpeg로 세그먼트 생성)**

```bash
ffmpeg -i response.wav -c:a aac -b:a 128k -f hls \\
  -hls_time 2 -hls_list_size 0 output.m3u8
```

**2. 백엔드**

- output.m3u8 경로를 API로 노출
- 프론트엔드는 video.js 등으로 `.m3u8` 재생

```java
@GetMapping("/hls-url")
public String getStreamUrl() {
    return "/media/output.m3u8";
}
```

**3. 프론트엔드**

```html
<video controls autoplay>
  <source src="/media/output.m3u8" type="application/x-mpegURL" />
</video>
```

**⚠️ 비추천 사유**

- 음성/영상 전용
- 응답 지연 큼
- ffmpeg, 인코딩 등 부가 리소스 필요

---

### 🔸 HTTP Streaming (SSE) - ✅ 추천 방식

**1. AI 서버 (FastAPI 기반 SSE 응답)**

```python
from fastapi import FastAPI
from fastapi.responses import StreamingResponse
import time

app = FastAPI()

def stream_llm_response():
    for token in ["안녕하세요", " ", "무엇을", " ", "도와드릴까요?"]:
        yield f"data: {token}\\n\\n"
        time.sleep(0.5)

@app.get("/stream", response_class=StreamingResponse)
def stream():
    return StreamingResponse(stream_llm_response(), media_type="text/event-stream")

```

**2. 백엔드(Spring Boot)에서 프록시 혹은 중계**

```java
@GetMapping("/llm/stream")
public ResponseEntity<StreamingResponseBody> forwardStream() {
    return ResponseEntity.ok()
        .header(HttpHeaders.CONTENT_TYPE, "text/event-stream")
        .body(outputStream -> {
            URL url = new URL("<http://ai-server:8000/stream>");
            InputStream input = url.openStream();
            input.transferTo(outputStream);
        });
}
```

**3. 프론트엔드**

```jsx
const source = new EventSource("/llm/stream");

source.onmessage = function(event) {
  console.log("응답:", event.data);
};
```

**✅ 장점**

- 지연 시간 짧음
- 영상/인코딩 불필요
- 텍스트 응답에 최적화
- Spring Boot + Python + JS 환경에서도 쉽게 연결 가능

---

## 📌 결론 및 권장 사항

> 🔍 LLM 응답과 같은 텍스트 기반 데이터의 실시간 스트리밍에는 HLS보다 HTTP Streaming(SSE) 방식이 현실적이고 최적의 선택입니다.
> 

### 📌 최종 권고안

- **LLM 응답 스트리밍에는 SSE 사용 권장**
- 구현 단순성, 지연 시간, 자원 효율성 측면에서 유리
- WebSocket은 양방향 필요할 때 보완 고려

---

## 📎 부록: 선택 가이드

| 조건 | 권장 방식 |
| --- | --- |
| 텍스트 실시간 응답 | ✅ SSE |
| 영상/오디오 스트리밍 | ❌ HLS |
| 쌍방향 대화 필요 | ⚠️ WebSocket |

[[참고 링크 | https://velog.io/@jeaun80/%EA%B2%BD%EB%A7%A4-%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-HLS-%EB%9D%BC%EC%9D%B4%EB%B8%8C%EC%8A%A4%ED%8A%B8%EB%A6%AC%EB%B0%8D-%EB%B0%A9%EC%8B%9D%ED%94%84%EB%A1%9C%ED%86%A0%EC%BD%9C-%EC%B0%A8%EC%9D%B4]]