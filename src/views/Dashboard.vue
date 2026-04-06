<template>
  <div class="app-container">
    <!-- SIDEBAR -->
    <aside class="sidebar">
      <div class="sidebar-brand">
        <div class="brand-icon">🔥</div>
        <div class="brand-info">
          <h2>SmartFire</h2>
          <span>Warehouse System</span>
        </div>
      </div>

      <nav class="sidebar-nav">
        <ul>
          <li v-for="item in menuItems" :key="item.name" 
              :class="{ active: activeMenu === item.name }" 
              @click="activeMenu = item.name">
            <span class="icon">{{ item.icon }}</span>
            <span class="label">{{ item.name }}</span>
          </li>
        </ul>
      </nav>

      <div class="sidebar-footer">
        <div class="device-id-box">
          <small>DEVICE ID</small>
          <p>ESP32-WH-01-Z1</p>
        </div>
      </div>
    </aside>

    <!-- MAIN AREA -->
    <main class="main-content">
      <!-- TOP HEADER -->
      <header class="top-nav">
        <div class="nav-left">
          <div class="status-pill">
            <span class="pulse-dot"></span> ONLINE
          </div>
          <span class="last-update">Last update: 11:47:41</span>
        </div>
        <div class="nav-right">
          <div class="top-icons">
            <span class="icon-btn">☀️</span>
            <span class="icon-btn">🔔</span>
          </div>
          <div class="user-profile">
            <div class="user-info">
              <span class="user-name">Admin User</span>
              <span class="user-role">Warehouse Manager</span>
            </div>
            <div class="user-avatar">AD</div>
          </div>
        </div>
      </header>

      <!-- DASHBOARD CONTENT -->
      <div class="content-wrapper">
        
        <!-- TOP 4 CARDS -->
        <div class="stats-grid">
          <div class="stat-card">
            <div class="card-body">
              <div class="card-text">
                <small>Current Status</small>
                <h2 class="status-normal">NORMAL</h2>
              </div>
              <div class="card-icon-box bg-green-soft">📈</div>
            </div>
          </div>

          <div class="stat-card">
            <div class="card-body">
              <div class="card-text">
                <small>Last Fire Detected</small>
                <h2>None</h2>
                <p class="sub-text">Last 24 hours</p>
              </div>
              <div class="card-icon-box bg-gray-soft">🔥</div>
            </div>
          </div>

          <div class="stat-card">
            <div class="card-body">
              <div class="card-text">
                <small>Pump State</small>
                <h2>IDLE</h2>
              </div>
              <div class="card-icon-box bg-gray-soft">⚙️</div>
            </div>
          </div>

          <div class="stat-card">
            <div class="card-body">
              <div class="card-text">
                <small>Water Level</small>
                <h2>45.6 <small>cm</small></h2>
                <p class="sub-text">Normal Level</p>
              </div>
              <div class="card-icon-box bg-blue-soft">🌊</div>
            </div>
          </div>
        </div>

        <!-- MIDDLE SECTION (CHART & HEALTH) -->
        <div class="middle-grid">
          <div class="content-card chart-container">
            <div class="card-header">
              <h3>Temperature & Humidity</h3>
              <p>Last 10 minutes</p>
            </div>
            <div class="chart-wrapper">
              <canvas id="mainChart"></canvas>
            </div>
          </div>

          <div class="content-card health-container">
            <div class="card-header">
              <h3>System Health</h3>
              <p>Device diagnostics</p>
            </div>
            <div class="health-list">
              <div class="health-item">
                <div class="h-icon">🛡️</div>
                <div class="h-info">
                  <strong>Status</strong>
                  <span>Device Online</span>
                </div>
                <div class="h-indicator green"></div>
              </div>
              <div class="health-item">
                <div class="h-icon">🕒</div>
                <div class="h-info">
                  <strong>Uptime</strong>
                  <span>12d 4h 32m</span>
                </div>
              </div>
              <div class="health-item">
                <div class="h-icon">📶</div>
                <div class="h-info">
                  <strong>Signal Strength</strong>
                  <span>-65 dBm (Good)</span>
                </div>
              </div>
            </div>
            <div class="firmware-box">
              <div class="f-info">
                <small>FIRMWARE VERSION</small>
                <p>v2.4.1-stable <span class="badge-latest">Latest</span></p>
              </div>
            </div>
          </div>
        </div>

        <!-- MANUAL CONTROLS -->
        <div class="bottom-grid">
          <div class="content-card control-card">
            <div class="card-header">
              <h3>Manual Controls</h3>
              <p>Override automated system</p>
            </div>
            <div class="control-buttons">
              <button class="btn btn-danger">🔥 Trigger Fire Simulation</button>
              <button class="btn btn-primary">💧 Manual Pump Activation</button>
              <button class="btn btn-outline">🔄 Reset System State</button>
            </div>
          </div>
        </div>

      </div>
    </main>
  </div>
</template>

<script>
import Chart from 'chart.js/auto'

export default {
  data() {
    return {
      activeMenu: 'Overview',
      menuItems: [
        { name: 'Overview', icon: '📁' },
        { name: 'Live Monitor', icon: '📊' },
        { name: 'History', icon: '🕒' },
        { name: 'Event Log', icon: '📑' },
        { name: 'Settings', icon: '⚙️' }
      ]
    }
  },
  mounted() {
    const ctx = document.getElementById('mainChart').getContext('2d');
    
    // Gradient for Humidity (Blue)
    const blueGrad = ctx.createLinearGradient(0, 0, 0, 300);
    blueGrad.addColorStop(0, 'rgba(59, 130, 246, 0.2)');
    blueGrad.addColorStop(1, 'rgba(59, 130, 246, 0)');

    // Gradient for Temperature (Red)
    const redGrad = ctx.createLinearGradient(0, 0, 0, 300);
    redGrad.addColorStop(0, 'rgba(244, 63, 94, 0.1)');
    redGrad.addColorStop(1, 'rgba(244, 63, 94, 0)');

    new Chart(ctx, {
      type: 'line',
      data: {
        labels: ['11:37', '11:38', '11:39', '11:40', '11:41', '11:42', '11:43', '11:44', '11:45', '11:46'],
        datasets: [
          {
            label: 'Humidity',
            data: [65, 72, 70, 64, 75, 73, 62, 72, 71, 62],
            borderColor: '#3b82f6',
            backgroundColor: blueGrad,
            fill: true,
            tension: 0.4,
            pointRadius: 3
          },
          {
            label: 'Temperature',
            data: [28, 30, 29, 27, 28, 29, 28, 28, 27, 28],
            borderColor: '#f43f5e',
            backgroundColor: redGrad,
            fill: true,
            tension: 0.4,
            pointRadius: 3
          }
        ]
      },
      options: {
        responsive: true,
        maintainAspectRatio: false,
        plugins: { legend: { display: false } },
        scales: {
          y: { min: 0, max: 100, grid: { color: '#f1f5f9' } },
          x: { grid: { display: false } }
        }
      }
    });
  }
}
</script>

<style scoped>
/* CSS RESET & VARIABLES */
:global(body), :global(html) {
  margin: 0; padding: 0;
  width: 100%; height: 100%;
  font-family: 'Inter', -apple-system, sans-serif;
  background: #f8fafc;
}

.app-container { display: flex; width: 100vw; height: 100vh; overflow: hidden; }

/* SIDEBAR */
.sidebar {
  width: 260px; background: #0f172a; color: white;
  display: flex; flex-direction: column; flex-shrink: 0;
}
.sidebar-brand { padding: 35px 25px; display: flex; align-items: center; gap: 12px; }
.brand-icon { background: #f43f5e; width: 40px; height: 40px; border-radius: 10px; display: flex; align-items: center; justify-content: center; font-size: 20px; }
.brand-info h2 { font-size: 1.1rem; margin: 0; letter-spacing: 0.5px; }
.brand-info span { font-size: 0.75rem; color: #64748b; }

.sidebar-nav { flex: 1; padding: 20px 15px; }
.sidebar-nav ul { list-style: none; padding: 0; }
.sidebar-nav li {
  display: flex; align-items: center; gap: 15px; padding: 14px 18px;
  color: #94a3b8; border-radius: 12px; cursor: pointer; transition: 0.3s;
}
.sidebar-nav li.active { background: #f43f5e; color: white; box-shadow: 0 10px 15px -3px rgba(244, 63, 94, 0.4); }

.sidebar-footer { padding: 25px; border-top: 1px solid rgba(255,255,255,0.05); }
.device-id-box { background: #1e293b; padding: 12px; border-radius: 10px; }
.device-id-box small { color: #64748b; font-size: 0.65rem; display: block; margin-bottom: 2px; }
.device-id-box p { font-size: 0.85rem; margin: 0; color: #f1f5f9; font-family: monospace; }

/* MAIN CONTENT */
.main-content { flex: 1; display: flex; flex-direction: column; overflow-y: auto; }

.top-nav {
  height: 80px; background: white; border-bottom: 1px solid #e2e8f0;
  display: flex; align-items: center; justify-content: space-between; padding: 0 40px;
}
.status-pill {
  background: #ecfdf5; color: #10b981; padding: 6px 14px; border-radius: 20px;
  font-size: 0.75rem; font-weight: bold; display: flex; align-items: center; gap: 8px;
}
.pulse-dot { width: 8px; height: 8px; background: #10b981; border-radius: 50%; }
.last-update { color: #94a3b8; font-size: 0.85rem; }

.nav-right { display: flex; align-items: center; gap: 30px; }
.top-icons { display: flex; gap: 15px; font-size: 1.2rem; color: #64748b; cursor: pointer; }
.user-profile { display: flex; align-items: center; gap: 12px; }
.user-info { text-align: right; }
.user-name { display: block; font-weight: bold; font-size: 0.9rem; color: #1e293b; }
.user-role { font-size: 0.75rem; color: #94a3b8; }
.user-avatar { width: 40px; height: 40px; background: #e2e8f0; border-radius: 50%; display: flex; align-items: center; justify-content: center; font-weight: bold; color: #64748b; }

/* CONTENT PADDING */
.content-wrapper { padding: 40px; display: flex; flex-direction: column; gap: 30px; }

/* STATS CARDS */
.stats-grid { display: grid; grid-template-columns: repeat(4, 1fr); gap: 24px; }
.stat-card { background: white; padding: 24px; border-radius: 20px; box-shadow: 0 1px 3px rgba(0,0,0,0.05); }
.card-body { display: flex; justify-content: space-between; align-items: center; }
.card-text small { color: #94a3b8; font-size: 0.75rem; font-weight: 600; display: block; margin-bottom: 8px; }
.status-normal { color: #10b981; }
.sub-text { font-size: 0.7rem; color: #cbd5e1; margin-top: 4px; }
.card-icon-box { width: 50px; height: 50px; border-radius: 14px; display: flex; align-items: center; justify-content: center; font-size: 1.4rem; }
.bg-green-soft { background: #f0fdf4; color: #10b981; }
.bg-gray-soft { background: #f8fafc; color: #94a3b8; }
.bg-blue-soft { background: #eff6ff; color: #3b82f6; }

/* MIDDLE GRID */
.middle-grid { display: grid; grid-template-columns: 2.2fr 1fr; gap: 24px; }
.content-card { background: white; border-radius: 24px; padding: 25px; box-shadow: 0 1px 3px rgba(0,0,0,0.05); }
.card-header h3 { font-size: 1.1rem; margin: 0; color: #1e293b; }
.card-header p { font-size: 0.8rem; color: #94a3b8; margin: 4px 0 0 0; }

.chart-wrapper { height: 350px; width: 100%; margin-top: 20px; }

/* HEALTH LIST */
.health-list { margin-top: 25px; display: flex; flex-direction: column; gap: 20px; }
.health-item { display: flex; align-items: center; gap: 15px; position: relative; }
.h-icon { width: 42px; height: 42px; background: #f8fafc; border-radius: 12px; display: flex; align-items: center; justify-content: center; font-size: 1.2rem; border: 1px solid #f1f5f9; }
.h-info strong { display: block; font-size: 0.85rem; color: #1e293b; }
.h-info span { font-size: 0.75rem; color: #94a3b8; }
.h-indicator { width: 8px; height: 8px; border-radius: 50%; position: absolute; right: 0; }
.h-indicator.green { background: #10b981; box-shadow: 0 0 10px rgba(16, 185, 129, 0.4); }

.firmware-box { margin-top: 30px; padding-top: 20px; border-top: 1px solid #f1f5f9; }
.f-info small { color: #94a3b8; font-size: 0.65rem; font-weight: 700; display: block; margin-bottom: 5px; }
.f-info p { font-size: 0.9rem; font-weight: bold; margin: 0; color: #475569; display: flex; align-items: center; justify-content: space-between; }
.badge-latest { background: #f1f5f9; color: #94a3b8; font-size: 0.6rem; padding: 3px 8px; border-radius: 6px; }

/* BUTTONS */
.control-buttons { display: flex; flex-direction: column; gap: 12px; margin-top: 20px; }
.btn { padding: 14px; border-radius: 12px; font-weight: bold; font-size: 0.9rem; cursor: pointer; border: none; transition: 0.2s; text-align: left; padding-left: 20px; }
.btn-danger { background: #f43f5e; color: white; }
.btn-primary { background: #3b82f6; color: white; }
.btn-outline { background: white; color: #475569; border: 1px solid #e2e8f0; }
.btn:hover { opacity: 0.9; transform: translateY(-1px); }

</style>