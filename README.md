# 🚀 Ubuntu Server Monitoring Stack

A comprehensive monitoring solution for Ubuntu servers using Prometheus, Grafana, Loki, and various exporters.

## 📋 Overview

This monitoring stack includes:

- **Prometheus**: Metrics collection and storage
- **Grafana**: Dashboard visualization
- **Loki**: Log aggregation and monitoring
- **Alertmanager**: Alert management
- **Node Exporter**: System metrics
- **cAdvisor**: Container metrics
- **Blackbox Exporter**: HTTP endpoint monitoring

## 🏗️ System Architecture

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Node Exporter │    │   cAdvisor      │    │ Blackbox Export │
│   (System)      │    │   (Containers)  │    │   (HTTP Check)  │
└─────────┬───────┘    └─────────┬───────┘    └─────────┬───────┘
          │                      │                      │
          └──────────────────────┼──────────────────────┘
                                 │
                    ┌─────────────▼─────────────┐
                    │       Prometheus          │
                    │     (Metrics Store)       │
                    └─────────────┬─────────────┘
                                  │
                    ┌─────────────▼─────────────┐
                    │      Alertmanager        │
                    │      (Alert Rules)       │
                    └─────────────┬─────────────┘
                                  │
                    ┌─────────────▼─────────────┐
                    │        Grafana           │
                    │     (Dashboards)         │
                    └──────────────────────────┘

┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Promtail      │    │      Loki       │    │     Grafana     │
│   (Log Agent)   │───▶│   (Log Store)   │◀───│   (Log View)    │
└─────────────────┘    └─────────────────┘    └─────────────────┘
```

## 🚀 Installation and Setup

### 1. Clone repository
```bash
git clone <repository-url>
cd monitoring
```

### 2. Start monitoring stack
```bash
docker-compose up -d
```

### 3. Check service status
```bash
docker-compose ps
```

## 🌐 Access Services

| Service | URL | Description |
|---------|-----|-------------|
| **Grafana** | http://localhost:3000 | Main dashboard (admin/admin) |
| **Prometheus** | http://localhost:9090 | Metrics and targets |
| **Alertmanager** | http://localhost:9093 | Alert management |
| **Loki** | http://localhost:3100 | Log aggregation |
| **cAdvisor** | http://localhost:8080 | Container metrics |

## 📊 Monitoring Capabilities

### 🔧 System Monitoring
- **CPU Usage**: CPU utilization, load average
- **Memory**: RAM usage, swap usage
- **Disk**: Disk space, I/O operations
- **Network**: Traffic, connections, bandwidth

### 🐳 Container Monitoring
- **Container Health**: Status, restart count
- **Resource Usage**: CPU, memory per container
- **Docker Stats**: Container metrics

### 📝 Log Monitoring
- **System Logs**: /var/log/syslog, auth.log
- **Container Logs**: Docker container logs
- **Application Logs**: Custom application logs

### 🌐 Application Monitoring
- **HTTP Endpoints**: Uptime, response time
- **Service Health**: Service availability
- **Performance**: Response codes, latency

## 📈 Grafana Dashboards

### Main Dashboard: "Ubuntu Server Monitoring"
- **CPU Usage**: Real-time CPU utilization
- **Memory Usage**: RAM usage percentage
- **Disk Usage**: Disk space utilization
- **Network Traffic**: Inbound/outbound traffic
- **Container Metrics**: CPU and memory of containers

### Log Dashboard
- **System Logs**: Real-time system log viewing
- **Container Logs**: Container log aggregation
- **Error Logs**: Error log filtering and analysis

## 🚨 Alerting Rules

### System Alerts
- **High CPU Usage**: > 80% for 5 minutes
- **High Memory Usage**: > 80% for 5 minutes
- **Low Disk Space**: < 10% available
- **Service Down**: Service unavailable

### Container Alerts
- **Container High CPU**: > 80% CPU usage
- **Container High Memory**: > 80% memory usage
- **Container Restart**: Container restart detected

## ⚙️ Configuration

### Prometheus Configuration
- **Scrape Interval**: 15 seconds
- **Evaluation Interval**: 15 seconds
- **Retention**: 15 days (default)

### Alertmanager Configuration
- **Group Wait**: 10 seconds
- **Group Interval**: 10 seconds
- **Repeat Interval**: 1 hour

### Loki Configuration
- **Retention**: 7 days
- **Chunk Period**: 168 hours
- **Max Entries**: 5000 per query

## 🔧 Customization

### Add custom metrics
1. Create custom exporter
2. Add scrape config in `prometheus.yml`
3. Create dashboard in Grafana

### Add log sources
1. Update `promtail-config.yml`
2. Add log paths
3. Configure parsing rules

### Custom alerts
1. Add rules in `alert_rules.yml`
2. Configure routing in `alertmanager.yml`
3. Test alerts

## 🛠️ Troubleshooting

### Check logs
```bash
# View logs of all services
docker-compose logs

# View logs of specific service
docker-compose logs prometheus
docker-compose logs grafana
```

### Check metrics
```bash
# Check Prometheus targets
curl http://localhost:9090/api/v1/targets

# Check Loki health
curl http://localhost:3100/ready
```

### Restart services
```bash
# Restart all
docker-compose restart

# Restart specific service
docker-compose restart prometheus
```

## 📚 Useful Commands

### Docker Management
```bash
# View resource usage
docker stats

# View logs real-time
docker-compose logs -f

# Backup volumes
docker run --rm -v monitoring_grafana-data:/data -v $(pwd):/backup alpine tar czf /backup/grafana-backup.tar.gz -C /data .
```

### Monitoring Commands
```bash
# Check Prometheus targets
curl -s http://localhost:9090/api/v1/targets | jq

# Check alerts
curl -s http://localhost:9090/api/v1/alerts | jq

# Check Loki labels
curl -s http://localhost:3100/loki/api/v1/labels | jq
```

## 🔒 Security Notes

- Change default Grafana password
- Configure firewall for ports
- Use HTTPS in production
- Backup configuration and data regularly

## 📞 Support

If you encounter issues, check:
1. Service logs
2. Network connectivity
3. Resource usage
4. Configuration files

---

**Happy Monitoring! 🎉**
