---
layout: default
title: Contact
permalink: /contact/
---
<section class="band contact" id="contact">
<p class="eyebrow">Contact</p>
<h1>Who's writing today?</h1>
<p class="lede">Pick one and the postcard below changes to fit.</p>
<div class="ctabs" role="group" aria-label="Who is writing" hidden>
  <button type="button" class="ctab" data-tab="brand" aria-pressed="true"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><rect x="3" y="7" width="18" height="13" rx="2.5"/><path d="M9 7V5.5A1.5 1.5 0 0 1 10.5 4h3A1.5 1.5 0 0 1 15 5.5V7M3 13h18"/></svg>I'm a brand</button>
  <button type="button" class="ctab" data-tab="question" aria-pressed="false"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M5 5h14a2 2 0 0 1 2 2v8a2 2 0 0 1-2 2h-7l-5 4v-4H5a2 2 0 0 1-2-2V7a2 2 0 0 1 2-2z"/><path d="M9.7 9.6a2.3 2.3 0 1 1 3.3 2.1c-.6.3-1 .8-1 1.4M12 14.8v.01"/></svg>I have a question</button>
  <button type="button" class="ctab" data-tab="hi" aria-pressed="false"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M12 20s-7.5-4.6-7.5-10A4.3 4.3 0 0 1 12 7.3 4.3 4.3 0 0 1 19.5 10c0 5.4-7.500 10-7.500 10z"/></svg>Just saying hi</button>
</div>
<div class="cpost">
<svg class="cpm" viewBox="0 0 90 90" fill="none" stroke="currentColor" stroke-width="1.6" aria-hidden="true"><circle cx="38" cy="45" r="28"/><circle cx="38" cy="45" r="21" stroke-width="1"/><text x="38" y="42" text-anchor="middle" font-family="DM Sans,sans-serif" font-size="6.4" font-weight="700" letter-spacing="1" fill="currentColor" stroke="none">LOWCOUNTRY</text><text x="38" y="53" text-anchor="middle" font-family="DM Sans,sans-serif" font-size="6.4" font-weight="700" letter-spacing="1" fill="currentColor" stroke="none">SC</text><path d="M62 33q5-4 10 0t10 0M62 43q5-4 10 0t10 0M62 53q5-4 10 0t10 0"/></svg>
<div class="cpanel" id="p-brand" data-panel="brand">
  <h2>Let's work together</h2>
  <p class="range">Food, fitness, jewelry, home, games and more. If it fits real life, I can show it.</p>
  <div class="offers">
    <div class="offer"><h3>Paid placements</h3><p>Your product featured on Palmetto Postcard, in a post or video built around how I'd really use it.</p></div>
    <div class="offer"><h3>UGC for your ads</h3><p>Photos and videos made for your brand's pages and ads, in your product's world.</p></div>
  </div>
  <div class="btns"><a class="btn" href="mailto:{{ site.email }}?subject=Brand%20partnership">Email about a partnership</a></div>
</div>
<div class="cpanel" id="p-question" data-panel="question">
  <h2>Ask Steph anything</h2>
  <form id="qform" action="mailto:{{ site.email }}" method="post" enctype="text/plain">
    <fieldset class="topics"><legend>What's it about?</legend>
      <label><input type="radio" name="topic" value="A recipe" checked><span>A recipe</span></label>
      <label><input type="radio" name="topic" value="Something you posted"><span>Something you posted</span></label>
      <label><input type="radio" name="topic" value="A product you shared"><span>A product you shared</span></label>
      <label><input type="radio" name="topic" value="Something else"><span>Something else</span></label>
    </fieldset>
    <label class="qlabel" for="qmsg">Your question</label>
    <textarea id="qmsg" name="message" rows="4" placeholder="Type your question here"></textarea>
    <p class="qerr" id="qerr" aria-live="polite"></p>
    <button class="btn" type="submit">Send to Steph</button>
    <p class="qnote">This opens your email app with your question filled in.</p>
  </form>
</div>
<div class="cpanel" id="p-hi" data-panel="hi">
  <h2>Come say hi</h2>
  <p>Tried something you saw here? Tag me and I'll see it.</p>
  <div class="socials" aria-label="Find Steph on social">
    <a href="{{ site.social.instagram }}" aria-label="Instagram"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><rect x="3.5" y="3.5" width="17" height="17" rx="5"/><circle cx="12" cy="12" r="4"/><circle cx="17.2" cy="6.8" r=".6" fill="currentColor"/></svg></a>
    <a href="{{ site.social.facebook }}" aria-label="Facebook"><svg viewBox="0 0 24 24" fill="currentColor" aria-hidden="true"><path d="M13.6 21v-7.5h2.5l.4-3h-2.9V8.7c0-.9.3-1.4 1.5-1.4h1.5V4.6c-.3 0-1.2-.1-2.2-.1-2.2 0-3.7 1.3-3.7 3.8v2.2H8.2v3h2.5V21h2.9z"/></svg></a>
    <a href="{{ site.social.tiktok }}" aria-label="TikTok"><svg viewBox="0 0 24 24" fill="currentColor" aria-hidden="true"><path d="M15.6 3c.3 2.3 1.6 3.7 3.9 3.9v3c-1.4.1-2.7-.4-3.9-1.2v6.1c0 3.2-2.6 5.7-5.7 5.7S4.2 19 4.2 15.8s2.6-5.7 5.7-5.7c.3 0 .6 0 .9.1v3.1c-.3-.1-.6-.2-.9-.2-1.4 0-2.6 1.1-2.6 2.6s1.2 2.6 2.6 2.6 2.6-1.1 2.6-2.6V3h3.1z"/></svg></a>
  </div>
  <p>Prefer email? <a class="mailhi" href="mailto:{{ site.email }}?subject=Hi%20from%20a%20reader">Say hi by email</a>.</p>
  <p class="sign">Talk soon, Steph</p>
</div>
</div>
</section>
<script>
(function(){
var tabs=document.querySelector('.ctabs'),btns=[].slice.call(document.querySelectorAll('.ctab')),panels=[].slice.call(document.querySelectorAll('.cpanel')),post=document.querySelector('.cpost');
function show(k,pop){panels.forEach(function(p){p.hidden=p.dataset.panel!==k});btns.forEach(function(b){b.setAttribute('aria-pressed',b.dataset.tab===k)});
if(pop){post.classList.remove('pop');void post.offsetWidth;post.classList.add('pop')}}
tabs.hidden=false;post.classList.add('js');
btns.forEach(function(b){b.addEventListener('click',function(){show(b.dataset.tab,true);history.replaceState(null,'','#'+b.dataset.tab)})});
var h=location.hash.slice(1);show(['brand','question','hi'].indexOf(h)>-1?h:'brand',false);
var f=document.getElementById('qform');
f.addEventListener('submit',function(e){e.preventDefault();var m=document.getElementById('qmsg'),er=document.getElementById('qerr');
if(!m.value.trim()){er.textContent='Type your question first.';m.focus();return}
var t=f.querySelector('input[name=topic]:checked').value;
location.href='mailto:{{ site.email }}?subject='+encodeURIComponent('Question: '+t)+'&body='+encodeURIComponent(m.value.trim())});
document.getElementById('qmsg').addEventListener('input',function(){document.getElementById('qerr').textContent=''});
})();
</script>
