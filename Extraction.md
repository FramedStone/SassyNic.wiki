### How SassyNic detects and nagivates through elements?
- The key concepts of detection(s) and navigation(s) resolves around these `3` things:
    1. [Message Passing](https://developer.chrome.com/docs/extensions/develop/concepts/messaging)
    2. [MutationObserver](https://developer.mozilla.org/en-US/docs/Web/API/MutationObserver)
    3. [executeScript](https://developer.chrome.com/docs/extensions/reference/api/scripting)

<br>

### Message Passing
Due to `service_worker/background scripts` and `content_scripts` each having different behaviors:
- `service_worker/background scripts` in **SassyNic** are used to monitor web browser's tabs changes, such as tab's "updated", "refreshed", "closed" info and more. It also uses *dynamic script injection* with `executeScript` to interact with DOM's elements as some of the DOM's elements are generated dynamically or restricted by [CSP (Content Security Policy)](https://developer.mozilla.org/en-US/docs/Web/HTTP/CSP).