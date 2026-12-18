/**
 * Stash 实时网速与节点测速磁贴脚本（重写稳定版）
 */

const TEST_URL = "https://speed.cloudflare.com/__down?bytes=500000"; // 500KB 测速包
const API_URL = "http://127.0.0.1:9090/traffic";
const API_SECRET = ""; // 如果主配置有 secret 填在这里

function formatSpeed(bytesPerSec) {
  if (!bytesPerSec || isNaN(bytesPerSec) || bytesPerSec <= 0) return "0 B/s";
  if (bytesPerSec < 1024) return `${bytesPerSec.toFixed(0)} B/s`;
  if (bytesPerSec < 1024 * 1024) return `${(bytesPerSec / 1024).toFixed(1)} KB/s`;
  return `${(bytesPerSec / 1024 / 1024).toFixed(2)} MB/s`;
}

function runFallbackTest() {
  const start = Date.now();
  $httpClient.get({ url: TEST_URL, timeout: 5 }, function (error, response, data) {
    if (error || !data) {
      $done({
        title: "实时网速监控",
        content: "测速请求超时\n请检查当前节点或网络",
        icon: "exclamationmark.triangle",
        iconColor: "#FBBF24",
        backgroundColor: "#3B1D2A",
      });
      return;
    }

    const elapsedSec = Math.max((Date.now() - start) / 1000, 0.05);
    const bytes = typeof data === "string" ? data.length : (data.byteLength || 500000);
    const speed = formatSpeed(bytes / elapsedSec);
    const ms = Date.now() - start;

    $done({
      title: "实时网速监控",
      content: `↓ 下行速率: ${speed}\n⏱ 响应耗时: ${ms} ms`,
      icon: "speedometer",
      iconColor: "#34D399",
      backgroundColor: "#1E1E2E",
    });
  });
}

// 优先尝试读取本地 9090 接口，失败或未开启则自动走下行测速
const headers = API_SECRET ? { Authorization: `Bearer ${API_SECRET}` } : {};
$httpClient.get({ url: API_URL, headers: headers, timeout: 1 }, function (err, resp, data) {
  if (!err && data) {
    try {
      const firstLine = String(data).trim().split("\n")[0];
      const json = JSON.parse(firstLine);
      if (typeof json.down === "number" && typeof json.up === "number") {
        $done({
          title: "实时网速监控",
          content: `↓ 下载: ${formatSpeed(json.down)}\n↑ 上传: ${formatSpeed(json.up)}`,
          icon: "speedometer",
          iconColor: "#38BDF8",
          backgroundColor: "#1E1E2E",
        });
        return;
      }
    } catch (e) {
      // 解析失败时自动降级
    }
  }
  runFallbackTest();
});
