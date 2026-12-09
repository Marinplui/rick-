<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<meta name="robots" content="noindex">
<title>VIP独家 · 限时解锁</title>
<style>
*{margin:0;padding:0;box-sizing:border-box}
body{background:#0d0d0d;color:#eee;font-family:system-ui,"PingFang SC","Microsoft YaHei",sans-serif}
header{display:flex;justify-content:space-between;align-items:center;padding:14px 18px;border-bottom:1px solid #222}
.logo{color:#ff2d55;font-weight:700;font-size:18px}
.badge{background:#ff2d55;color:#fff;font-size:11px;padding:3px 8px;border-radius:3px;font-weight:700}
.hero{text-align:center;padding:36px 18px;background:linear-gradient(135deg,#2a0a12,#0d0d0d)}
.hero h1{font-size:22px;margin-bottom:8px}
.hero p{color:#aaa;font-size:13px;margin-bottom:20px}
.btn{background:linear-gradient(135deg,#ff2d55,#c00);color:#fff;border:0;padding:13px 36px;font-size:15px;font-weight:600;border-radius:6px;box-shadow:0 4px 20px rgba(255,45,85,.35)}
.grid{display:grid;grid-template-columns:repeat(2,1fr);gap:12px;padding:18px}
.card{background:#151515;border:1px solid #222;border-radius:8px;overflow:hidden;cursor:pointer}
.thumb{position:relative;aspect-ratio:16/10;background:linear-gradient(145deg,#2a1a2a,#1a0a1a);display:flex;align-items:center;justify-content:center}
/* 缩略图上的时长和VIP标签 */
.thumb::after{content:"▶";color:rgba(255,255,255,.3);font-size:24px}
.duration{position:absolute;bottom:6px;right:6px;background:rgba(0,0,0,.75);color:#fff;font-size:10px;padding:2px 5px;border-radius:3px;z-index:2}
.vip-tag{position:absolute;top:0;left:0;background:linear-gradient(135deg,#ffd700,#ff8c00);color:#000;font-size:10px;font-weight:700;padding:2px 6px;border-bottom-right-radius:6px;z-index:2}
.card p{font-size:12px;padding:10px;color:#ccc;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
/* 逼真的加载遮罩层 */
#loading{display:none;position:fixed;top:0;left:0;width:100%;height:100%;background:#0a0a0a;z-index:999;flex-direction:column;align-items:center;justify-content:center}
.spinner{width:40px;height:40px;border:4px solid #222;border-top-color:#ff2d55;border-radius:50%;animation:spin 1s linear infinite;margin-bottom:20px}
@keyframes spin{to{transform:rotate(360deg)}}
#load-text{color:#aaa;font-size:14px;letter-spacing:1px}
/* 视频播放区 */
#v{display:none;text-align:center;padding:20px}
#v h2{font-size:20px;margin-bottom:8px;color:#ff2d55}
.sub{color:#888;font-size:12px;margin-bottom:14px}
.wrap{position:relative;padding-bottom:56.25%;height:0;border-radius:10px;overflow:hidden;background:#000;border:1px solid #333;box-shadow:0 0 20px rgba(255,45,85,.1)}
.wrap iframe{position:absolute;top:0;left:0;width:100%;height:100%;border:0}
.tip{color:#666;font-size:12px;margin-top:20px;line-height:1.6}
</style>
</head>
<body>

<div id="g">
<header><div class="logo">VIP<span style="color:#fff;font-size:12px;font-weight:400"> EXCLUSIVE</span></div><div class="badge">18+</div></header>
<div class="hero">
<h1>今日精选 · 限时解锁</h1>
<p>白丝 / 黑丝 / 明星 / 高清私密内容<br>仅限会员观看</p>
<button class="btn" onclick="go()">立即进入完整版</button>
</div>
<div class="grid">
<div class="card" onclick="go()"><div class="thumb"><span class="vip-tag">VIP</span><span class="duration">04:15</span></div><p>白丝玉足 极致诱惑 4K</p></div>
<div class="card" onclick="go()"><div class="thumb" style="background:linear-gradient(145deg,#1a1a2a,#0a0a1a)"><span class="vip-tag">VIP</span><span class="duration">02:30</span></div><p>黑丝长腿 夜店风</p></div>
<div class="card" onclick="go()"><div class="thumb" style="background:linear-gradient(145deg,#2a1a1a,#1a0a0a)"><span class="vip-tag">VIP</span><span class="duration">10:05</span></div><p>清纯白丝学生装</p></div>
<div class="card" onclick="go()"><div class="thumb" style="background:linear-gradient(145deg,#2a2a1a,#1a1a0a)"><span class="vip-tag">VIP</span><span class="duration">08:12</span></div><p>明星私密流出 完整版</p></div>
</div>
<p style="text-align:center;color:#555;font-size:11px;padding:20px">仅限年满18周岁用户 · 继续浏览即确认年龄</p>
</div>

<!-- 这个就是逼真的加载界面 -->
<div id="loading">
<div class="spinner"></div>
<p id="load-text">正在验证VIP身份...</p>
</div>

<!-- 视频区域 -->
<div id="v">
<h2>🎉 恭喜你被 Rickroll 了</h2>
<p class="sub">VIP专属私密通道 · 请勿外传</p>
<div class="wrap"><iframe src="https://player.bilibili.com/player.html?bvid=BV1Px411w7FH&page=1&high_quality=1&danmaku=0&autoplay=1" allowfullscreen allow="autoplay"></iframe></div>
<p class="tip">Never Gonna Give You Up — Rick Astley<br>没声音就点一下视频区域</p>
</div>

<script>
function go(){
// 隐藏首页，显示加载框
document.getElementById('g').style.display='none';
document.getElementById('loading').style.display='flex';

// 模拟加载的文字变化（骗人的）
let texts = [
"正在验证VIP身份...",
"正在分配高速节点...",
"正在解密高清视频源...",
"即将开始播放..."
];
let i = 0;
let timer = setInterval(() => {
document.getElementById('load-text').innerText = texts[i];
i++;
if(i >= texts.length){
clearInterval(timer);
setTimeout(() => {
// 加载结束后显示视频
document.getElementById('loading').style.display='none';
document.getElementById('v').style.display='block';
scrollTo(0,0);
}, 800); // 停顿一下再出视频
}
}, 700); // 每0.7秒换一句提示词
}
</script>
</body>
</html>
