const API_URL = "[http://127.0.0.1:9090/traffic](http://127.0.0.1:9090/traffic)";
const TEST_URL = "[https://speed.cloudflare.com/__down?bytes=500000](https://speed.cloudflare.com/__down?bytes=500000)";

function fmt(bytes) {
  if (!bytes || bytes <= 0) return "0 B/s";
  if (bytes < 1024) return bytes.toFixed(0) + " B/s";
  if (bytes < 1048576) return (bytes / 1024).toFixed(1) + " KB/s";
  return (bytes / 1048576).toFixed(2) + " MB/s";
}

function testSpeed() {
  const start = Date.now();
  $httpClient.get({ url: TEST_URL, timeout: 5 }, function (err, resp, data) {
    if (err || !data) {
      $done({
        title: "实时网速监控",
        content: "节点测速超时\n请检查当前节点",
        icon: "exclamationmark.triangle",
        backgroundColor: "#3B1D2A",
      });
      return;
    }
    const sec = Math.max((Date.now() - start) / 1000, 0.05);
    const len = typeof data === "string" ? data.length : (data.byteLength || 500000);
    $done({
      title: "实时网速监控",
      content: "↓ 下行估算: " + fmt(len / sec) + "\n⏱ 耗时: " + (Date.now() - start) + " ms",
      icon: "speedometer",
      backgroundColor: "#1E1E2E",
    });
  });
}

$httpClient.get({ url: API_URL, timeout: 1 }, function (err, resp, data) {
  if (!err && data) {
    try {
      const line = String(data).trim().split("\n")[0];
      const obj = JSON.parse(line);
      if (typeof obj.down === "number" && typeof obj.up === "number") {
        $done({
          title: "实时网速监控",
          content: "↓ 下载: " + fmt(obj.down) + "\n↑ 上传: " + fmt(obj.up),
          icon: "speedometer",
          backgroundColor: "#1E1E2E",
        });
        return;
      }
    } catch (e) {}
  }
  testSpeed();
});
