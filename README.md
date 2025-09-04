# R2 Bucket Preview CORS Issue Demo

这个项目演示了在使用 Cloudflare R2 存储桶的 preview URL 时遇到的 CORS 问题，以及如何通过添加 `cache: "no-cache"` 选项来解决这个问题。

## 问题描述

当使用 Cloudflare R2 存储桶的 **preview URL** 时，如果直接使用 `fetch()` 下载文件，会遇到 CORS 错误。这是因为 preview URL 返回的响应中缺少必要的 `Access-Control-Allow-Origin` 头部。

## 解决方案

通过在 fetch 请求中添加 `{cache: "no-cache"}` 选项，可以强制浏览器绕过缓存，从而避免 CORS 问题。

### 错误的方式 ❌

```javascript
// 这种方式可能会遇到 CORS 错误
fetch('https://your-r2-bucket.com/file.png')
  .then(response => response.blob())
  .then(blob => {
    // 下载文件
  });
```

### 正确的方式 ✅

```javascript
// 添加 cache: "no-cache" 选项
fetch('https://your-r2-bucket.com/file.png', {
  cache: "no-cache"
})
  .then(response => response.blob())
  .then(blob => {
    // 成功下载文件
  });
```

## 技术原理

**为什么添加 `cache: "no-cache"` 能解决问题？**

1. R2 的 preview URL 在某些情况下可能不包含正确的 CORS 头部
2. 浏览器缓存可能保存了没有 CORS 头部的响应
3. 使用 `cache: "no-cache"` 强制浏览器重新请求，获取包含正确头部的响应
4. 这确保了跨域请求能够正常工作

## 演示

本项目包含一个完整的 HTML 演示页面，展示了：

- ❌ 不使用 `cache: "no-cache"` 的错误方式
- ✅ 使用 `cache: "no-cache"` 的正确方式
- 🔍 CORS 头部检查功能
- 📋 详细的技术说明

## 使用方法

1. 克隆这个仓库
2. 在浏览器中打开 `index.html`
3. 点击不同的下载按钮来体验差异
4. 查看浏览器控制台了解详细信息

## 测试文件

演示使用的测试文件：`https://3drpg.zzzzeng.site/1.png`

## 注意事项

- 这个问题主要出现在使用 R2 preview URL 时
- 如果使用自定义域名且正确配置了 CORS，可能不会遇到此问题
- `cache: "no-cache"` 是一个通用的解决方案，适用于大多数情况

## 贡献

如果你发现了其他解决方案或改进建议，欢迎提交 Issue 或 Pull Request。

## 许可证

MIT License