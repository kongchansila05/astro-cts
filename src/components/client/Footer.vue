<template>
  <div class="footer-line">
  </div>
    <footer class="footer">
      <div class="footer-container">
        <!-- Logo & Description -->
        <div class="footer-brand">
          <img src="https://cts-sport.com//wp-content/uploads/2022/04/logo-web.png" alt="Logo" class="footer-logo" />
          <p class="footer-desc">
            CTS Sport — Your ultimate destination for sports news, highlights, and deep insights. Stay connected with the latest games and athletes.
          </p>
        </div>

        <!-- Social Links -->
        <div class="footer-social">
          <a href="/" aria-label="Facebook"><LucideFacebook /></a>
          <a href="/" aria-label="Instagram"><LucideInstagram /></a>
          <a href="/" aria-label="Twitter"><LucideTwitter /></a>
          <a href="/" aria-label="LinkedIn"><LucideLinkedin /></a>
        </div>

        <!-- Footer Links -->
        <div class="footer-links">
          <div class="link-section">
            <h4>About</h4>
            <ul>
              <li><a href="/about">Our Story</a></li>
              <li><a href="/team">Team</a></li>
              <li><a href="/careers">Careers</a></li>
            </ul>
          </div>
          <div class="link-section">
            <h4>Support</h4>
            <ul>
              <li><a href="/help">Help Center</a></li>
              <li><a href="/contact">Contact Us</a></li>
              <li><a href="/privacy">Privacy Policy</a></li>
            </ul>
          </div>
        </div>
      </div>

      <div class="footer-bottom">
        <p>© {{ new Date().getFullYear() }} CTS Sport. All rights reserved.</p>
      </div>
    </footer>
</template>

<script setup>
import { Facebook as LucideFacebook, Instagram as LucideInstagram, Twitter as LucideTwitter, Linkedin as LucideLinkedin } from "lucide-vue-next";
</script>

<style scoped>
.footer {
  color: #fff;
  padding: 20px;
  background:#131323
}
.footer-line{
    content: '';
    position: absolute;
    left: 0;
    background-image: radial-gradient(ellipse farthest-corner at 50% 50%, #fff 0%, transparent 50%);
    height: 1px;
    width: 100%;
}
.footer-container {
  display: flex;
  flex-wrap: wrap;
  justify-content: space-between;
  gap: 40px;
  max-width: 1200px;
  margin: 0 auto;
}

.footer-brand {
  flex: 1 1 250px;
}

.footer-logo {
  width: 150px;
  margin-bottom: 20px;
}

.footer-desc {
  font-size: 0.9rem;
  line-height: 1.5;
  color: #ccc;
}

.footer-social {
  display: flex;
  gap: 15px;
  margin: 20px 0;
}

.footer-social a {
  display: flex;
  justify-content: center;
  align-items: center;
  background: #1a1423;
  border-radius: 50%;
  width: 40px;
  height: 40px;
  color: #fff;
  transition: transform 0.3s, background 0.3s;
}

.footer-social a:hover {
  transform: scale(1.1);
  background: #5b214d;
}

.footer-links {
  display: flex;
  flex: 2 1 400px;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 20px;
}

.link-section h4 {
  font-size: 1rem;
  margin-bottom: 10px;
  color: #fff;
}

.link-section ul {
  list-style: none;
  padding: 0;
  margin: 0;
}

.link-section ul li a {
  display: block;
  color: #ccc;
  font-size: 0.9rem;
  margin-bottom: 6px;
  text-decoration: none;
  transition: color 0.3s;
}

.link-section ul li a:hover {
  color: #5b214d;
}

.footer-bottom {
  text-align: center;
  margin-top: 40px;
  border-top: 1px solid #2a1f4b;
  padding-top: 20px;
  font-size: 0.8rem;
  color: #999;
}

/* Responsive */
@media (max-width: 768px) {
  .footer-container {
    flex-direction: column;
    align-items: center;
    gap: 10px;
  }
  .footer-links {
    align-items: center;
    flex:0;
  }
  .link-section {
    text-align: center;
  }
  .footer-brand{
      flex: 1 1 150px;
      text-align:center
  }
}
</style>
