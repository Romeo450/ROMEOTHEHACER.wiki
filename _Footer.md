
 
Updated `index.html`, `about.html`, `contact.html` code:
```html
<footer class="custom-footer">
  <div class="footer-content">
    <div class="footer-links">
      <ul>
        <li><a href="#">Home</a></li>
        <li><a href="about.html">About</a></li>
        <li><a href="contact.html">Contact</a></li>
      </ul>
    </div>
    <div class="footer-social">
      <ul>
        <li><a href="#" target="_blank"><i class="fab fa-twitter"></i></a></li>
        <li><a href="#" target="_blank"><i class="fab fa-linkedin"></i></a></li>
        <li><a href="#" target="_blank"><i class="fab fa-github"></i></a></li>
      </ul>
    </div>
    <div class="footer-copyright">
      <p>&copy; 2023 ROMEO THE HACKER. All rights reserved.</p>
    </div>
  </div>
</footer>
```
Updated `styles.css` code:
```css
/* Custom Footer Styles */
.custom-footer {
  background-color: #33CC33; /* Neon Green Accent */
  color: #fff; /* White Text */
  padding: 2em;
  text-align: center;
  clear: both;
}
.footer-content {
  max-width: 1200px;
  margin: 0 auto;
  display: flex;
  justify-content: space-between;
}
.footer-links ul,
.footer-social ul {
  list-style: none;
  margin: 0;
  padding: 0;
}
.footer-links li,
.footer-social li {
  display: inline-block;
  margin-right: 20px;
}
.footer-copyright {
  margin-top: 20px;
}
```
 steps?