# Tournment-hub<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Tournament Hub | Free Fire</title>
<style>
*{box-sizing:border-box}body{margin:0;font-family:Arial,sans-serif;background:#07070d;color:#fff}
header{padding:70px 7% 55px;text-align:center;background:radial-gradient(circle,#6d19a844,transparent 55%),#0b0812}
.logo{font-size:16px;letter-spacing:3px;color:#b85cff;font-weight:900}.hero{font-size:clamp(45px,9vw,82px);margin:12px 0;text-transform:uppercase}.hero span{color:#b85cff}.sub{color:#bbb;font-size:18px}
section{padding:50px 7%;max-width:1050px;margin:auto}.title{text-align:center;font-size:34px;margin-bottom:28px}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(210px,1fr));gap:16px}.card{background:#11111c;border:1px solid #2a2637;border-radius:16px;padding:22px}.card h3{margin:0 0 8px;color:#c16cff}.value{font-size:25px;font-weight:900}
.prizes .card{text-align:center}.prizes .value{font-size:32px}
.schedule{display:grid;gap:14px}.slot{padding:20px;background:#11111c;border-left:4px solid #b64cff;border-radius:12px;display:flex;justify-content:space-between;gap:15px}
form{background:#11111c;border:1px solid #292638;border-radius:18px;padding:25px}label{display:block;margin:14px 0 7px;color:#ddd}input{width:100%;padding:13px;border-radius:9px;border:1px solid #353044;background:#080811;color:white;font-size:15px}
button{margin-top:20px;width:100%;padding:15px;border:0;border-radius:10px;background:#a844ff;color:#fff;font-weight:900;font-size:16px;cursor:pointer}
.note{color:#999;font-size:13px;margin-top:12px;text-align:center}footer{text-align:center;color:#777;padding:28px;border-top:1px solid #1b1924}
@media(max-width:600px){.slot{display:block}.slot strong{display:block;margin-top:8px}}
</style>
</head>
<body>
<header>
<div class="logo">TOURNAMENT HUB</div>
<h1 class="hero">FREE FIRE <span>TOURNAMENT</span></h1>
<p class="sub">12 Teams • Competitive Battle • Register Your Squad</p>
</header>

<section>
<h2 class="title">Tournament Details</h2>
<div class="grid">
<div class="card"><h3>Teams</h3><div class="value">12 Teams / Match</div></div>
<div class="card"><h3>Entry Fee</h3><div class="value">₹40 / Team</div></div>
<div class="card"><h3>Saturday</h3><div class="value">6:00 PM – 9:00 PM</div></div>
<div class="card"><h3>Sunday</h3><div class="value">12:00 PM – 3:00 PM</div></div>
</div>
</section>

<section>
<h2 class="title">🏆 Prize Details</h2>
<div class="grid prizes">
<div class="card"><h3>BOOYAH TEAM</h3><div class="value">₹200</div></div>
<div class="card"><h3>2ND PLACE TEAM</h3><div class="value">₹100</div></div>
<div class="card"><h3>TOTAL PRIZE POOL</h3><div class="value">₹300</div></div>
</div>
</section>

<section>
<h2 class="title">Match Schedule</h2>
<div class="schedule">
<div class="slot"><b>Saturday</b><strong>6:00 PM – 9:00 PM</strong></div>
<div class="slot"><b>Sunday</b><strong>12:00 PM – 3:00 PM</strong></div>
</div>
</section>

<section id="payment">
<h2 class="title">UPI Payment</h2>
<div class="card" style="max-width:650px;margin:auto;text-align:center">
<h3>Entry Fee: ₹40 / Team</h3>
<p style="color:#bbb;margin:10px 0">Pay using UPI to complete your registration.</p>
<div class="value" style="margin:15px 0">UPI Number: 9908928063</div>
<a class="btn" href="upi://pay?pa=9908928063&pn=Tournament%20Hub&am=40&cu=INR" style="display:inline-block;background:#a844ff;color:white;text-decoration:none;padding:13px 22px;border-radius:10px;font-weight:900">Pay ₹40 via UPI</a>
<p class="note">After payment, enter your transaction/UTR number below.</p>
</div>
</section>

<section id="register">
<h2 class="title">Team Registration</h2>
<form id="regForm">
<label>Team Name *</label><input required name="team" placeholder="Enter team name">
<label>Captain Name *</label><input required name="captain" placeholder="Enter captain name">
<label>Captain Free Fire UID *</label><input required name="uid1" placeholder="Enter UID">
<label>Player 2 Name</label><input name="p2" placeholder="Player 2">
<label>Player 2 Free Fire UID</label><input name="u2" placeholder="UID">
<label>Player 3 Name</label><input name="p3" placeholder="Player 3">
<label>Player 3 Free Fire UID</label><input name="u3" placeholder="UID">
<label>Player 4 Name</label><input name="p4" placeholder="Player 4">
<label>Player 4 Free Fire UID</label><input name="u4" placeholder="UID">
<label>UPI Transaction / UTR Number *</label><input required name="utr" placeholder="Enter payment transaction ID / UTR"><label>WhatsApp / Contact Number *</label><input required name="phone" type="tel" placeholder="Enter contact number">
button type="submit">Register Team – ₹40 Paid</button>
<div class="note">Please complete the ₹40 UPI payment and enter the UTR number before submitting.</div>
</form>
</section>

<footer>© 2026 Tournament Hub • Free Fire Tournament</footer>
<script>
document.getElementById('regForm').addEventListener('submit',function(e){
 e.preventDefault();
 alert('Registration form submitted! Add your WhatsApp number or backend to receive entries.');
});
</script>
</body>
</html>
