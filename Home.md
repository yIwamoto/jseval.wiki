<html>
<head>
<meta charset="UTF-8">
<title>JSEvaluteCode</title>
<style>
/* header */
.header .title {
    font-weight: bold;
}
/* container */
.container {
    display: flex;
}
.container .code,
.container .renderer {
    height: 80%;
    width: 48%;
}
.container .code {
    resize: none;
}
.container .renderer {
    border: 1px solid #cacaca;
    overflow: scroll;
}
</style>
</head>
<body>
    <div class="header">
        <span class="title">Sandbox</span>
        <button id="run">実行</button>
        <button id="outClear">出力をクリア</button>
    </div>
    <div class="container">
        <textarea id="code" class="code"></textarea>
        <div id="renderer" class="renderer"></div>
    </div>
<script>
window.addEventListener('DOMContentLoaded', () => {
    const $ = (selector, ...args) =>
        document.querySelector(selector, args);
    const origLog = console.log;
    console.log = (...args) => {
        const $r = $('#renderer');
        $r.innerText = `${$r.innerText}\n${args[0]}`;
        $r.scrollTop = $r.scrollTop + $r.clientHeight;
        origLog.apply(console, args);
    }
    $('#run').addEventListener('click', () => {
        try {
            const code = $('#code').value;
            localStorage.setItem('jsevalCode',
                code.split('\n').join('<LF>'));
            eval(code);
        } catch (e) {
            console.log(e);
        }
    });
    $('#outClear').addEventListener('click',
        () => $('#renderer').innerText = '');
    setTimeout(() => {
        $('#code').innerText =
            (localStorage.getItem('jsevalCode') || '')
                .split('<LF>').join('\n');
    }, 200);
    window.addEventListener('keyup', e => {
        if (e.ctrlKey && e.code == 'Enter') {
            $('#run').dispatchEvent(new Event('click'));
        }
    });
});
</script>
</body>
</html>