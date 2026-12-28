<div class="landing">
  <section class="landing-hero" aria-labelledby="hero-title">
    <div>
      <h1 id="hero-title">Different machines.<br><em>Common ground.</em></h1>
      <p class="hero-intro">Netatalk is free and open source, cross-platform file sharing with roots in the Mac ecosystem. Connect Linux, *BSD, macOS and classic Macs over AFP, the Apple Filing Protocol: run the server, use the client, or both.</p>
      <div class="hero-actions">
        <a class="landing-button primary" href="https://netatalk.io/manual/en/">Explore the Server <span aria-hidden="true">→</span></a>
        <a class="landing-button secondary" href="https://netatalk.io/client/manual/en/">Explore the Client <span aria-hidden="true">→</span></a>
      </div>
    </div>
    <img class="hero-art" src="https://netatalk.io/gfx/landing-hero.svg" width="640" height="560" alt="">
  </section>
  <div class="landing-paths">
    <section class="path-card" aria-labelledby="server-title">
      <div class="path-heading"><img src="https://netatalk.io/gfx/logo-mark.svg" width="48" height="48" alt=""><h2 id="server-title">Netatalk Server</h2></div>
      <p>Share files from Linux, *BSD, macOS and other Unix-like systems. Supports Time Machine backups, Spotlight search, and AppleTalk for the oldest Macs.</p>
      <div class="command-box">
        <div class="command-top">
          <label for="server-platform">Install on</label>
          <select id="server-platform" data-command="server-command" data-guide="server-guide">
            <option data-command="docker pull netatalk/netatalk" data-guide="https://netatalk.io/containers.html">Docker</option>
            <option data-match="Macintosh" data-command="brew install netatalk" data-guide="https://netatalk.io/docs/Installing-Netatalk-on-macOS.html">macOS</option>
            <option data-match="Debian" data-command="sudo apt install netatalk" data-guide="https://netatalk.io/docs/Installing-Netatalk-on-Debian-Linux.html">Debian</option>
            <option data-match="Ubuntu" data-command="sudo apt install netatalk" data-guide="https://netatalk.io/docs/Installing-Netatalk-on-Ubuntu.html">Ubuntu</option>
            <option data-match="Fedora" data-command="sudo dnf install netatalk" data-guide="https://netatalk.io/docs/Installing-Netatalk-on-Fedora-Linux.html">Fedora</option>
            <option data-match="FreeBSD" data-command="sudo pkg install netatalk4" data-guide="https://netatalk.io/docs/Installing-Netatalk-on-FreeBSD.html">FreeBSD</option>
            <option data-match="OpenBSD" data-command="doas pkg_add netatalk3" data-guide="https://netatalk.io/docs/Installing-Netatalk-on-OpenBSD.html">OpenBSD</option>
          </select>
        </div>
        <div class="command-row"><span aria-hidden="true">$</span><code id="server-command">docker pull netatalk/netatalk</code><button type="button" data-copy="server-command" aria-label="Copy server install command">Copy</button></div>
        <p>Next: <a id="server-guide" href="https://netatalk.io/containers.html">Docker setup guide</a>. Not listed? See <a href="https://netatalk.io/download.html">all downloads</a>.</p>
      </div>
      <ul class="path-links">
        <li><a href="https://netatalk.io/docs/Getting-Started.html">Getting started with the server</a></li>
        <li><a href="https://netatalk.io/manual/en/Configuration.html">Configuration</a></li>
        <li><a href="https://netatalk.io/install.html">Build from source</a></li>
      </ul>
    </section>
    <section class="path-card" aria-labelledby="client-title">
      <div class="path-heading"><img src="https://netatalk.io/gfx/warp-mark.svg" width="48" height="48" alt=""><h2 id="client-title">Netatalk Client</h2></div>
      <p>Mount AFP shares or browse them from the command line. Connects to Netatalk, older Macs, Time Capsules and other AFP devices from Linux, *BSD and macOS.</p>
      <div class="command-box">
        <div class="command-top">
          <label for="client-platform">Install on</label>
          <select id="client-platform" data-command="client-command">
            <option data-match="Macintosh" data-command="sudo port install netatalk_client">macOS (MacPorts)</option>
            <option data-match="Debian|Ubuntu|X11; Linux" data-command="sudo apt install netatalk-client">Debian / Ubuntu</option>
            <option data-match="Fedora" data-command="sudo dnf install netatalk-client">Fedora</option>
            <option data-match="FreeBSD" data-command="sudo pkg install netatalk-client">FreeBSD</option>
            <option data-match="OpenBSD" data-command="doas pkg_add netatalk-client">OpenBSD</option>
          </select>
        </div>
        <div class="command-row"><span aria-hidden="true">$</span><code id="client-command">sudo port install netatalk_client</code><button type="button" data-copy="client-command" aria-label="Copy client install command">Copy</button></div>
        <p><strong>Work in progress:</strong> only MacPorts has a package so far, with more on the way. Until then, <a href="https://netatalk.io/client/manual/en/installation.html">build from source</a>.</p>
      </div>
      <ul class="path-links">
        <li><a href="https://netatalk.io/client/manual/en/getting_started.html">Getting started with the client</a></li>
        <li><a href="https://netatalk.io/client/manual/en/features.html">Features and compatibility</a></li>
        <li><a href="https://netatalk.io/client/manual/en/installation.html">Build from source</a></li>
      </ul>
    </section>
  </div>
  <p class="landing-more">Around <a href="https://www.netatalk.org/">since 1990</a>, and still in active development. Read the <a href="https://netatalk.io/archive.html">latest news</a> or <a href="https://netatalk.io/contributing.html">get involved</a>.</p>
</div>
<script>
(function () {
  /* Preselect the option whose data-match fits the browser. Most Linux browsers
     don't name the distribution; without a match the first option stays. */
  document.querySelectorAll("select[data-command]").forEach(function (select) {
    var command = document.getElementById(select.dataset.command);
    var guide = document.getElementById(select.dataset.guide);
    Array.from(select.options).forEach(function (option) {
      var match = option.dataset.match;
      if (match && new RegExp(match).test(navigator.userAgent)) option.selected = true;
    });
    function update() {
      var option = select.selectedOptions[0];
      command.textContent = option.dataset.command;
      if (!guide) return;
      guide.href = option.dataset.guide;
      guide.textContent = option.text + " setup guide";
    }
    select.addEventListener("change", update);
    update();
  });
  document.querySelectorAll("[data-copy]").forEach(function (button) {
    var code = document.getElementById(button.dataset.copy);
    function report(text) {
      button.textContent = text;
      setTimeout(function () { button.textContent = "Copy"; }, 2000);
    }
    function selectText() {
      window.getSelection().selectAllChildren(code);
      report("Selected");
    }
    button.addEventListener("click", function () {
      if (!navigator.clipboard) { selectText(); return; }
      navigator.clipboard.writeText(code.textContent).then(function () { report("Copied"); }, selectText);
    });
  });
})();
</script>
