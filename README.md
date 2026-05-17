# -my-ai-website
代码生成网址
<!DOCTYPE html>
<html lang="zh">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>AI 网站生成器</title>
<style>
body{margin:0;font-family:Arial;background:#0f172a;color:white;display:flex;flex-direction:column;height:100vh;}
header{padding:20px;background:#111827;font-size:24px;font-weight:bold;}
main{flex:1;display:flex;overflow:hidden;}
.left{width:35%;background:#111827;padding:20px;display:flex;flex-direction:column;gap:10px;}
textarea{flex:1;background:#1e293b;border:none;outline:none;resize:none;padding:15px;color:white;font-size:16px;border-radius:12px;}
button{padding:12px;border:none;border-radius:12px;background:#38bdf8;font-size:16px;font-weight:bold;cursor:pointer;}
iframe{flex:1;border:none;background:white;}
.status{font-size:14px;opacity:0.8;margin-top:5px;}
</style>
</head>
<body>

<header>AI 网站生成器</header>

<main>
<div class="left">
<textarea id="prompt" placeholder="输入你想生成的网站描述，例如：科技感官网"></textarea>
<button onclick="generateWebsite()">生成网站</button>
<div class="status" id="status">等待生成...</div>
</div>

<iframe id="preview"></iframe>
</main>

<script>
// 这里的 AI_KEY 替换成你自己的 DeepSeek 或 OpenAI Key
const AI_KEY = "你的APIKEY";
const API_URL = "https://api.deepseek.com/chat/completions"; // 可改成其他 AI 提供商

let currentHTML = "";

async function generateWebsite() {
    const prompt = document.getElementById("prompt").value;
    if (!prompt) return alert("请输入指令！");

    document.getElementById("status").innerText = "AI 正在生成...";

    try {
        const response = await fetch(API_URL, {
            method: "POST",
            headers: {
                "Content-Type": "application/json",
                "Authorization": "Bearer " + AI_KEY
            },
            body: JSON.stringify({
                model: "deepseek-chat",
                messages: [
                    { role: "system", content: "你是一个网站生成AI，只返回完整HTML代码，不要解释。" },
                    { role: "user", content: prompt }
                ],
                temperature: 0.7
            })
        });

        const data = await response.json();
        currentHTML = data.choices[0].message.content;
        document.getElementById("preview").srcdoc = currentHTML;
        document.getElementById("status").innerText = "生成成功";
    } catch (err) {
        console.error(err);
        document.getElementById("status").innerText = "生成失败";
        alert("生成失败：" + err.message);
    }
}
</script>

</body>
</html>
