const express = require('express');
const os = require('os');

const app = express();
const PORT = process.env.PORT || 3000;
const APP_VERSION = process.env.APP_VERSION || 'v1.0';

app.get('/', (req, res) => {
  res.send(`
    <div style="font-family: sans-serif; text-align: center; margin-top: 60px;">
      <h1>AWS IaaS + Jenkins + Kubernetes DevOps Pipeline</h1>
      <p><strong>Version:</strong> ${APP_VERSION}</p>
      <p><strong>Served by Pod:</strong> ${os.hostname()}</p>
      <p><strong>Timestamp:</strong> ${new Date().toISOString()}</p>
    </div>
  `);
});

app.get('/healthz', (req, res) => {
  res.status(200).json({ status: 'healthy', pod: os.hostname() });
});

app.listen(PORT, '0.0.0.0', () => {
  console.log(`Server running on port ${PORT}`);
});const express = require('express');
const os = require('os');

const app = express();
const PORT = process.env.PORT || 3000;
const APP_VERSION = process.env.APP_VERSION || 'v1.0';

app.get('/', (req, res) => {
  res.send(`
    <div style="font-family: sans-serif; text-align: center; margin-top: 60px;">
      <h1>AWS IaaS + Jenkins + Kubernetes DevOps Pipeline</h1>
      <p><strong>Version:</strong> ${APP_VERSION}</p>
      <p><strong>Served by Pod:</strong> ${os.hostname()}</p>
      <p><strong>Timestamp:</strong> ${new Date().toISOString()}</p>
    </div>
  `);
});

app.get('/healthz', (req, res) => {
  res.status(200).json({ status: 'healthy', pod: os.hostname() });
});

app.listen(PORT, '0.0.0.0', () => {
  console.log(`Server running on port ${PORT}`);
});