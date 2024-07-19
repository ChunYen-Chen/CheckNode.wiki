Test page

Test Test

Test Test [[Home|Home]]
new branch

<div class="code-block">
    <pre><code id="command">git clone https://github.com/repository.git</code></pre>
    <button onclick="copyCommand()">Copy Command</button>
</div>

<script>
    function copyCommand() {
        const commandElement = document.getElementById('command');
        const textarea = document.createElement('textarea');
        textarea.value = commandElement.textContent.trim();
        document.body.appendChild(textarea);
        textarea.select();
        document.execCommand('copy');
        document.body.removeChild(textarea);
        alert('Command copied to clipboard!');
    }
</script>