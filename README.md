/**
 * Stash 实时网速与节点测速磁贴脚本
 * 优先读取 Stash 本地 external-controller (/traffic) 获取实时上传/下载速率
 * 若未开启 external-controller，自动降级为下载小文件估算当前节点下行速率
 */

const API_URL = "http://127.0.0.1:9090/traffic";
const API_SECRET = ""; // 如果主配置设置了 secret，填在这里
const FALLBACK_TEST_URL = "https://speed.cloudflare.com/__down?bytes=500000"; // 500KB 快速测速包

function formatSpeed(bytesPerSec) {
  if (!bytesPerSec || bytesPerSec <= 0) return "0 B/s";
  if (bytesPerSec < 1024) return `${bytesPerSec.toFixed(0)} B/s`;
  if (bytesPerSec < 1024 * 1024) return `${(bytesPerSec / 1024).toFixed(1)} KB/s`;
  return `${(bytesPerSec / 1024 / 1024).toFixed(2)} MB/s`;
}

function getLocalTraffic() {
  return new Promise((resolve, reject) => {
    const headers = {};
    if (API_SECRET) {
      headers["Authorization"] = `Bearer ${API_SECRET}`;
    }
    $httpClient.get(
      { url: API_URL, headers, timeout: 1.5 },
      (err, resp, data) => {
        if (err || !data) {
          return reject(err || new Error("No data from /traffic"));
        }
        try {
          const line = data.trim().split("\n")[0];
          const json = JSON.parse(line);
          if (typeof json.down === "number" && typeof json.up === "number") {
            return resolve(json);
          }
          reject(new Error("Invalid traffic payload"));
        } catch (e) {
          reject(e);
        }
      }
    );
  });
}

function fallbackSpeedTest() {
  return new Promise((resolve) => {
    const start = Date.now();
    $httpClient.get(
      { url: FALLBACK_TEST_URL, timeout: 5 },
      (err, resp, data) => {
        if (err || !data) {
          return resolve({ ok: false, speed: 0, ms: 0 });
        }
        const elapsedSec = Math.max((Date.now() - start) / 1000, 0.1);
        const bytes = typeof data === "string" ? data.length : (data.byteLength || 500000);
        resolve({
          ok: true,
          speed: bytes / elapsedSec,
          ms: Date.now() - start,
        });
      }
    );
  });
}

(async () => {
  try {
    // 1. 优先读取 Stash 本地实时流量接口
    const traffic = await getLocalTraffic();
    $done({
      title: "实时网速监控",
      content: `↓ 下载: ${formatSpeed(traffic.down)}\n↑ 上传: ${formatSpeed(traffic.up)}`,
      icon: "speedometer",
      iconColor: "#38BDF8",
      backgroundColor: "#1E1E2E",
    });
  } catch (e) {
    // 2. 降级为当前节点实时下行估算
    const test = await fallbackSpeedTest();
    if (test.ok) {
      $done({
        title: "节点实时测速",
        content: `↓ 下行估算: ${formatSpeed(test.speed)}\n⏱ 耗时: ${test.ms} ms (降级模式)`,
        icon: "bolt.horizontal.circle",
        iconColor: "#34D399",
        backgroundColor: "#1E2E2E",
      });
    } else {
      $done({
        title: "实时网速监控",
        content: "未能连接 9090 API\n且降级测速超时，请检查节点",
        icon: "exclamationmark.triangle",
        iconColor: "#FBBF24",
        backgroundColor: "#3B1D2A",
      });
    }
  }
})();
