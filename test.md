test whether wiki suits for recording

```json
{
  "annotations": {
    "list": [
      {
        "builtIn": 1,
        "datasource": "-- Grafana --",
        "enable": true,
        "hide": true,
        "iconColor": "rgba(0, 211, 255, 1)",
        "name": "Annotations & Alerts",
        "type": "dashboard"
      }
    ]
  },
  "editable": true,
  "gnetId": null,
  "graphTooltip": 0,
  "id": 3,
  "iteration": 1624249119848,
  "links": [],
  "panels": [
    {
      "collapsed": false,
      "datasource": null,
      "gridPos": {
        "h": 1,
        "w": 24,
        "x": 0,
        "y": 0
      },
      "id": 28,
      "panels": [],
      "title": "Memory",
      "type": "row"
    },
    {
      "datasource": null,
      "fieldConfig": {
        "defaults": {
          "color": {
            "mode": "thresholds"
          },
          "mappings": [],
          "thresholds": {
            "mode": "absolute",
            "steps": [
              {
                "color": "green",
                "value": null
              },
              {
                "color": "red",
                "value": 80
              }
            ]
          }
        },
        "overrides": []
      },
      "gridPos": {
        "h": 5,
        "w": 5,
        "x": 0,
        "y": 1
      },
      "id": 14,
      "options": {
        "colorMode": "value",
        "graphMode": "area",
        "justifyMode": "auto",
        "orientation": "auto",
        "reduceOptions": {
          "calcs": [
            "lastNotNull"
          ],
          "fields": "",
          "values": false
        },
        "text": {},
        "textMode": "auto"
      },
      "pluginVersion": "7.5.5",
      "targets": [
        {
          "exemplar": true,
          "expr": "count(node_cpu_seconds_total{instance=~\"$instance\", mode=\"system\"})",
          "hide": false,
          "interval": "",
          "legendFormat": "",
          "refId": "A"
        }
      ],
      "timeFrom": null,
      "timeShift": null,
      "title": "CPU Cores",
      "type": "stat"
    },
    {
      "aliasColors": {},
      "bars": false,
      "dashLength": 10,
      "dashes": false,
      "datasource": "prom-109",
      "description": "by (mode) 时，就只保留 mode label，所以 job, instance, cpu 都丢弃了 ",
      "fieldConfig": {
        "defaults": {},
        "overrides": []
      },
      "fill": 1,
      "fillGradient": 0,
      "gridPos": {
        "h": 8,
        "w": 6,
        "x": 6,
        "y": 1
      },
      "hiddenSeries": false,
      "id": 26,
      "legend": {
        "avg": false,
        "current": false,
        "max": false,
        "min": false,
        "show": true,
        "total": false,
        "values": false
      },
      "lines": true,
      "linewidth": 2,
      "nullPointMode": "null",
      "options": {
        "alertThreshold": true
      },
      "percentage": false,
      "pluginVersion": "7.5.5",
      "pointradius": 2,
      "points": false,
      "renderer": "flot",
      "seriesOverrides": [],
      "spaceLength": 10,
      "stack": false,
      "steppedLine": false,
      "targets": [
        {
          "exemplar": true,
          "expr": "100 - (avg by (instance) (irate(node_cpu_seconds_total{job=\"$job\",instance=~\"$instance\", mode=\"idle\"}[30s])) * 100)",
          "hide": true,
          "interval": "",
          "legendFormat": "a",
          "refId": "A"
        },
        {
          "exemplar": true,
          "expr": "avg by (instance) (irate(node_cpu_seconds_total{job=\"$job\",instance=~\"$instance\", mode!=\"idle\"}[30s]))",
          "hide": true,
          "interval": "",
          "legendFormat": "b",
          "refId": "B"
        },
        {
          "exemplar": true,
          "expr": "avg by (mode) (irate(node_cpu_seconds_total{job=\"$job\",instance=~\"$instance\", mode!=\"idle\"}[30s]))",
          "hide": false,
          "interval": "",
          "legendFormat": "avg by mode irate : {{mode}}",
          "refId": "C"
        },
        {
          "exemplar": true,
          "expr": "avg (irate(node_cpu_seconds_total{job=\"$job\",instance=~\"$instance\", mode!=\"idle\"}[30s]))",
          "hide": true,
          "interval": "",
          "legendFormat": "avg irate (???)",
          "refId": "D"
        },
        {
          "exemplar": true,
          "expr": "sum by (mode) (irate(node_cpu_seconds_total{job=\"$job\",instance=~\"$instance\", mode!=\"idle\"}[30s]))",
          "hide": true,
          "interval": "",
          "legendFormat": "sum by mode irate",
          "refId": "E"
        }
      ],
      "thresholds": [],
      "timeFrom": null,
      "timeRegions": [],
      "timeShift": null,
      "title": "CPU",
      "tooltip": {
        "shared": true,
        "sort": 0,
        "value_type": "individual"
      },
      "type": "graph",
      "xaxis": {
        "buckets": null,
        "mode": "time",
        "name": null,
        "show": true,
        "values": []
      },
      "yaxes": [
        {
          "$$hashKey": "object:573",
          "format": "percentunit",
          "label": null,
          "logBase": 1,
          "max": null,
          "min": null,
          "show": true
        },
        {
          "$$hashKey": "object:574",
          "format": "short",
          "label": null,
          "logBase": 1,
          "max": null,
          "min": null,
          "show": true
        }
      ],
      "yaxis": {
        "align": false,
        "alignLevel": null
      }
    },
    {
      "aliasColors": {},
      "bars": false,
      "dashLength": 10,
      "dashes": false,
      "datasource": "prom-109",
      "fieldConfig": {
        "defaults": {},
        "overrides": []
      },
      "fill": 1,
      "fillGradient": 0,
      "gridPos": {
        "h": 8,
        "w": 6,
        "x": 12,
        "y": 1
      },
      "hiddenSeries": false,
      "id": 24,
      "legend": {
        "avg": false,
        "current": false,
        "max": false,
        "min": false,
        "show": true,
        "total": false,
        "values": false
      },
      "lines": true,
      "linewidth": 2,
      "nullPointMode": "null",
      "options": {
        "alertThreshold": true
      },
      "percentage": false,
      "pluginVersion": "7.5.5",
      "pointradius": 2,
      "points": false,
      "renderer": "flot",
      "seriesOverrides": [],
      "spaceLength": 10,
      "stack": false,
      "steppedLine": false,
      "targets": [
        {
          "exemplar": true,
          "expr": "100 - (avg by (instance) (irate(node_cpu_seconds_total{job=\"$job\",instance=~\"$instance\", mode=\"idle\"}[30s])) * 100)",
          "hide": true,
          "interval": "",
          "legendFormat": "a",
          "refId": "A"
        },
        {
          "exemplar": true,
          "expr": "avg by (instance) (irate(node_cpu_seconds_total{job=\"$job\",instance=~\"$instance\", mode!=\"idle\"}[30s]))",
          "hide": true,
          "interval": "",
          "legendFormat": "b",
          "refId": "B"
        },
        {
          "exemplar": true,
          "expr": "avg without (cpu) (irate(node_cpu_seconds_total{job=\"$job\",instance=~\"$instance\", mode!=\"idle\"}[30s]))",
          "hide": true,
          "interval": "",
          "legendFormat": "avg without cpu irate {{mode}}",
          "refId": "C"
        },
        {
          "exemplar": true,
          "expr": "avg (irate(node_cpu_seconds_total{job=\"$job\",instance=~\"$instance\", mode!=\"idle\"}[30s]))",
          "hide": true,
          "interval": "",
          "legendFormat": "avg irate (???)",
          "refId": "D"
        },
        {
          "exemplar": true,
          "expr": "sum by (mode) (irate(node_cpu_seconds_total{job=\"$job\",instance=~\"$instance\", mode!=\"idle\"}[30s]))",
          "hide": false,
          "interval": "",
          "legendFormat": "sum by mode irate:{{mode}}",
          "refId": "E"
        }
      ],
      "thresholds": [],
      "timeFrom": null,
      "timeRegions": [],
      "timeShift": null,
      "title": "CPU",
      "tooltip": {
        "shared": true,
        "sort": 0,
        "value_type": "individual"
      },
      "type": "graph",
      "xaxis": {
        "buckets": null,
        "mode": "time",
        "name": null,
        "show": true,
        "values": []
      },
      "yaxes": [
        {
          "$$hashKey": "object:573",
          "format": "percentunit",
          "label": null,
          "logBase": 1,
          "max": null,
          "min": null,
          "show": true
        },
        {
          "$$hashKey": "object:574",
          "format": "short",
          "label": null,
          "logBase": 1,
          "max": null,
          "min": null,
          "show": true
        }
      ],
      "yaxis": {
        "align": false,
        "alignLevel": null
      }
    },
    {
      "aliasColors": {},
      "bars": false,
      "dashLength": 10,
      "dashes": false,
      "datasource": "prom-109",
      "fieldConfig": {
        "defaults": {},
        "overrides": []
      },
      "fill": 1,
      "fillGradient": 0,
      "gridPos": {
        "h": 8,
        "w": 6,
        "x": 18,
        "y": 1
      },
      "hiddenSeries": false,
      "id": 25,
      "legend": {
        "avg": false,
        "current": false,
        "max": false,
        "min": false,
        "show": false,
        "total": false,
        "values": false
      },
      "lines": true,
      "linewidth": 2,
      "nullPointMode": "null",
      "options": {
        "alertThreshold": true
      },
      "percentage": false,
      "pluginVersion": "7.5.5",
      "pointradius": 2,
      "points": false,
      "renderer": "flot",
      "seriesOverrides": [],
      "spaceLength": 10,
      "stack": false,
      "steppedLine": false,
      "targets": [
        {
          "exemplar": true,
          "expr": "100 - (avg by (instance) (irate(node_cpu_seconds_total{job=\"$job\",instance=~\"$instance\", mode=\"idle\"}[30s])) * 100)",
          "hide": true,
          "interval": "",
          "legendFormat": "a",
          "refId": "A"
        },
        {
          "exemplar": true,
          "expr": "avg by (instance) (irate(node_cpu_seconds_total{job=\"$job\",instance=~\"$instance\", mode!=\"idle\"}[30s]))",
          "hide": true,
          "interval": "",
          "legendFormat": "b",
          "refId": "B"
        },
        {
          "exemplar": true,
          "expr": "avg without (cpu) (irate(node_cpu_seconds_total{job=\"$job\",instance=~\"$instance\", mode!=\"idle\"}[30s]))",
          "hide": true,
          "interval": "",
          "legendFormat": "avg without cpu irate {{mode}}",
          "refId": "C"
        },
        {
          "exemplar": true,
          "expr": "avg (irate(node_cpu_seconds_total{job=\"$job\",instance=~\"$instance\", mode!=\"idle\"}[30s]))",
          "hide": true,
          "interval": "",
          "legendFormat": "avg irate (???)",
          "refId": "D"
        },
        {
          "exemplar": true,
          "expr": "sum by (cpu) (irate(node_cpu_seconds_total{job=\"$job\",instance=~\"$instance\", mode!=\"idle\"}[30s]))",
          "hide": false,
          "interval": "",
          "legendFormat": "sum by cpu irate:{{cpu}}",
          "refId": "E"
        }
      ],
      "thresholds": [],
      "timeFrom": null,
      "timeRegions": [],
      "timeShift": null,
      "title": "CPU",
      "tooltip": {
        "shared": true,
        "sort": 0,
        "value_type": "individual"
      },
      "type": "graph",
      "xaxis": {
        "buckets": null,
        "mode": "time",
        "name": null,
        "show": true,
        "values": []
      },
      "yaxes": [
        {
          "$$hashKey": "object:573",
          "format": "percentunit",
          "label": null,
          "logBase": 1,
          "max": null,
          "min": null,
          "show": true
        },
        {
          "$$hashKey": "object:574",
          "format": "short",
          "label": null,
          "logBase": 1,
          "max": null,
          "min": null,
          "show": true
        }
      ],
      "yaxis": {
        "align": false,
        "alignLevel": null
      }
    },
    {
      "aliasColors": {},
      "bars": false,
      "dashLength": 10,
      "dashes": false,
      "datasource": "prom-109",
      "description": "without  (cpu)时，不仅剩下mode,还有job, instance, 且job,instance 各vector 都一样，所以avg 后，和 avg by (mode) 是完全相同的",
      "fieldConfig": {
        "defaults": {},
        "overrides": []
      },
      "fill": 1,
      "fillGradient": 0,
      "gridPos": {
        "h": 8,
        "w": 6,
        "x": 0,
        "y": 6
      },
      "hiddenSeries": false,
      "id": 2,
      "legend": {
        "avg": false,
        "current": false,
        "max": false,
        "min": false,
        "show": true,
        "total": false,
        "values": false
      },
      "lines": true,
      "linewidth": 2,
      "nullPointMode": "null",
      "options": {
        "alertThreshold": true
      },
      "percentage": false,
      "pluginVersion": "7.5.5",
      "pointradius": 2,
      "points": false,
      "renderer": "flot",
      "seriesOverrides": [],
      "spaceLength": 10,
      "stack": false,
      "steppedLine": false,
      "targets": [
        {
          "exemplar": true,
          "expr": "100 - (avg by (instance) (irate(node_cpu_seconds_total{job=\"$job\",instance=~\"$instance\", mode=\"idle\"}[30s])) * 100)",
          "hide": true,
          "interval": "",
          "legendFormat": "a",
          "refId": "A"
        },
        {
          "exemplar": true,
          "expr": "avg by (instance) (irate(node_cpu_seconds_total{job=\"$job\",instance=~\"$instance\", mode!=\"idle\"}[30s]))",
          "hide": true,
          "interval": "",
          "legendFormat": "b",
          "refId": "B"
        },
        {
          "exemplar": true,
          "expr": "avg without (cpu) (irate(node_cpu_seconds_total{job=\"$job\",instance=~\"$instance\", mode!=\"idle\"}[30s]))",
          "hide": false,
          "interval": "",
          "legendFormat": "avg without cpu irate : {{mode}}",
          "refId": "C"
        },
        {
          "exemplar": true,
          "expr": "avg (irate(node_cpu_seconds_total{job=\"$job\",instance=~\"$instance\", mode!=\"idle\"}[30s]))",
          "hide": true,
          "interval": "",
          "legendFormat": "avg irate (???)",
          "refId": "D"
        },
        {
          "exemplar": true,
          "expr": "sum by (mode) (irate(node_cpu_seconds_total{job=\"$job\",instance=~\"$instance\", mode!=\"idle\"}[30s]))",
          "hide": true,
          "interval": "",
          "legendFormat": "sum by mode irate",
          "refId": "E"
        }
      ],
      "thresholds": [],
      "timeFrom": null,
      "timeRegions": [],
      "timeShift": null,
      "title": "CPU",
      "tooltip": {
        "shared": true,
        "sort": 0,
        "value_type": "individual"
      },
      "type": "graph",
      "xaxis": {
        "buckets": null,
        "mode": "time",
        "name": null,
        "show": true,
        "values": []
      },
      "yaxes": [
        {
          "$$hashKey": "object:573",
          "format": "percentunit",
          "label": null,
          "logBase": 1,
          "max": null,
          "min": null,
          "show": true
        },
        {
          "$$hashKey": "object:574",
          "format": "short",
          "label": null,
          "logBase": 1,
          "max": null,
          "min": null,
          "show": true
        }
      ],
      "yaxis": {
        "align": false,
        "alignLevel": null
      }
    },
    {
      "aliasColors": {},
      "bars": false,
      "dashLength": 10,
      "dashes": false,
      "datasource": "prom-109",
      "fieldConfig": {
        "defaults": {},
        "overrides": []
      },
      "fill": 1,
      "fillGradient": 0,
      "gridPos": {
        "h": 8,
        "w": 6,
        "x": 6,
        "y": 9
      },
      "hiddenSeries": false,
      "id": 17,
      "legend": {
        "avg": false,
        "current": false,
        "max": false,
        "min": false,
        "show": true,
        "total": false,
        "values": false
      },
      "lines": true,
      "linewidth": 2,
      "nullPointMode": "null",
      "options": {
        "alertThreshold": true
      },
      "percentage": false,
      "pluginVersion": "7.5.5",
      "pointradius": 2,
      "points": false,
      "renderer": "flot",
      "seriesOverrides": [],
      "spaceLength": 10,
      "stack": false,
      "steppedLine": false,
      "targets": [
        {
          "expr": "irate(node_context_switches_total{instance=~\"$instance\"}[30s])",
          "hide": false,
          "interval": "",
          "legendFormat": "{{ instance }}",
          "refId": "A"
        }
      ],
      "thresholds": [],
      "timeFrom": null,
      "timeRegions": [],
      "timeShift": null,
      "title": "Context Switch",
      "tooltip": {
        "shared": true,
        "sort": 0,
        "value_type": "individual"
      },
      "type": "graph",
      "xaxis": {
        "buckets": null,
        "mode": "time",
        "name": null,
        "show": true,
        "values": []
      },
      "yaxes": [
        {
          "$$hashKey": "object:573",
          "format": "short",
          "label": null,
          "logBase": 1,
          "max": null,
          "min": null,
          "show": true
        },
        {
          "$$hashKey": "object:574",
          "format": "short",
          "label": null,
          "logBase": 1,
          "max": null,
          "min": null,
          "show": true
        }
      ],
      "yaxis": {
        "align": false,
        "alignLevel": null
      }
    },
    {
      "aliasColors": {},
      "bars": false,
      "dashLength": 10,
      "dashes": false,
      "datasource": "prom-109",
      "fieldConfig": {
        "defaults": {},
        "overrides": []
      },
      "fill": 1,
      "fillGradient": 0,
      "gridPos": {
        "h": 8,
        "w": 6,
        "x": 18,
        "y": 9
      },
      "hiddenSeries": false,
      "id": 21,
      "legend": {
        "avg": false,
        "current": false,
        "max": false,
        "min": false,
        "show": false,
        "total": false,
        "values": false
      },
      "lines": true,
      "linewidth": 2,
      "nullPointMode": "null",
      "options": {
        "alertThreshold": true
      },
      "percentage": false,
      "pluginVersion": "7.5.5",
      "pointradius": 2,
      "points": false,
      "renderer": "flot",
      "seriesOverrides": [],
      "spaceLength": 10,
      "stack": false,
      "steppedLine": false,
      "targets": [
        {
          "expr": "node_load1{instance=~\"$instance\"}",
          "hide": false,
          "interval": "",
          "legendFormat": "1min_{{instance}}",
          "refId": "C"
        },
        {
          "expr": "node_load5{instance=~\"$instance\"}",
          "hide": false,
          "interval": "",
          "legendFormat": "5min_{{instance}}",
          "refId": "A"
        },
        {
          "expr": "node_load15{instance=~\"$instance\"}",
          "hide": false,
          "interval": "",
          "legendFormat": "15min_{{instance}}",
          "refId": "B"
        }
      ],
      "thresholds": [],
      "timeFrom": null,
      "timeRegions": [],
      "timeShift": null,
      "title": "Load",
      "tooltip": {
        "shared": true,
        "sort": 0,
        "value_type": "individual"
      },
      "type": "graph",
      "xaxis": {
        "buckets": null,
        "mode": "time",
        "name": null,
        "show": true,
        "values": []
      },
      "yaxes": [
        {
          "$$hashKey": "object:573",
          "format": "short",
          "label": null,
          "logBase": 1,
          "max": null,
          "min": null,
          "show": true
        },
        {
          "$$hashKey": "object:574",
          "format": "short",
          "label": null,
          "logBase": 1,
          "max": null,
          "min": null,
          "show": true
        }
      ],
      "yaxis": {
        "align": false,
        "alignLevel": null
      }
    },
    {
      "aliasColors": {},
      "bars": false,
      "dashLength": 10,
      "dashes": false,
      "datasource": "prom-109",
      "fieldConfig": {
        "defaults": {},
        "overrides": []
      },
      "fill": 1,
      "fillGradient": 0,
      "gridPos": {
        "h": 8,
        "w": 6,
        "x": 0,
        "y": 14
      },
      "hiddenSeries": false,
      "id": 20,
      "legend": {
        "avg": false,
        "current": false,
        "max": false,
        "min": false,
        "show": false,
        "total": false,
        "values": false
      },
      "lines": true,
      "linewidth": 2,
      "nullPointMode": "null",
      "options": {
        "alertThreshold": true
      },
      "percentage": false,
      "pluginVersion": "7.5.5",
      "pointradius": 2,
      "points": false,
      "renderer": "flot",
      "seriesOverrides": [],
      "spaceLength": 10,
      "stack": false,
      "steppedLine": false,
      "targets": [
        {
          "expr": "sum(100 - (irate(node_cpu_seconds_total{instance=~\"$instance\", mode=\"idle\"}[1m])))) by (cpu)",
          "hide": true,
          "interval": "",
          "legendFormat": "{{ $core }}",
          "refId": "A"
        },
        {
          "exemplar": true,
          "expr": "sum(irate(node_cpu_seconds_total{instance=~\"$instance\", mode!=\"idle\"}[30s])) without (cpu)",
          "hide": false,
          "interval": "",
          "legendFormat": "",
          "refId": "B"
        },
        {
          "expr": "sum(rate(node_cpu_seconds_total{instance=~\"$instance\", mode!=\"idle\", cpu=~\"$core\"}[1m])) by (cpu) > 0.1",
          "hide": true,
          "interval": "",
          "legendFormat": "{{ cpu }}",
          "refId": "C"
        },
        {
          "exemplar": true,
          "expr": "irate(node_cpu_seconds_total{instance=~\"$instance\", mode!=\"idle\"}[30s])",
          "hide": true,
          "interval": "",
          "legendFormat": "",
          "refId": "D"
        }
      ],
      "thresholds": [],
      "timeFrom": null,
      "timeRegions": [],
      "timeShift": null,
      "title": "CPU Per Core > 10%",
      "tooltip": {
        "shared": true,
        "sort": 0,
        "value_type": "individual"
      },
      "type": "graph",
      "xaxis": {
        "buckets": null,
        "mode": "time",
        "name": null,
        "show": true,
        "values": []
      },
      "yaxes": [
        {
          "$$hashKey": "object:573",
          "format": "percent",
          "label": null,
          "logBase": 1,
          "max": null,
          "min": null,
          "show": true
        },
        {
          "$$hashKey": "object:574",
          "format": "short",
          "label": null,
          "logBase": 1,
          "max": null,
          "min": null,
          "show": true
        }
      ],
      "yaxis": {
        "align": false,
        "alignLevel": null
      }
    },
    {
      "collapsed": false,
      "datasource": null,
      "gridPos": {
        "h": 1,
        "w": 24,
        "x": 0,
        "y": 22
      },
      "id": 37,
      "panels": [],
      "title": "Memory",
      "type": "row"
    },
    {
      "aliasColors": {},
      "bars": false,
      "dashLength": 10,
      "dashes": false,
      "datasource": null,
      "fieldConfig": {
        "defaults": {},
        "overrides": []
      },
      "fill": 1,
      "fillGradient": 0,
      "gridPos": {
        "h": 10,
        "w": 24,
        "x": 0,
        "y": 23
      },
      "hiddenSeries": false,
      "id": 4,
      "legend": {
        "avg": false,
        "current": false,
        "max": false,
        "min": false,
        "show": true,
        "total": false,
        "values": false
      },
      "lines": true,
      "linewidth": 2,
      "nullPointMode": "null",
      "options": {
        "alertThreshold": true
      },
      "percentage": false,
      "pluginVersion": "7.5.5",
      "pointradius": 2,
      "points": false,
      "renderer": "flot",
      "seriesOverrides": [],
      "spaceLength": 10,
      "stack": false,
      "steppedLine": false,
      "targets": [
        {
          "expr": "node_memory_MemTotal_bytes{instance=~\"$instance\"}",
          "hide": false,
          "interval": "",
          "legendFormat": "total {{ $instance }}",
          "refId": "A"
        },
        {
          "expr": "node_memory_MemFree_bytes{instance=~\"$instance\"}",
          "interval": "",
          "legendFormat": "free",
          "refId": "B"
        },
        {
          "expr": "node_memory_SwapCached_bytes{instance=~\"$instance\"}",
          "interval": "",
          "legendFormat": "swapCached",
          "refId": "C"
        },
        {
          "expr": "node_memory_Mapped_bytes{instance=~\"$instance\"}",
          "interval": "",
          "legendFormat": "mapped",
          "refId": "D"
        },
        {
          "expr": "node_memory_Active_bytes{instance=~\"$instance\"}",
          "interval": "",
          "legendFormat": "active",
          "refId": "E"
        },
        {
          "expr": "node_memory_Buffers_bytes{instance=~\"$instance\"}",
          "interval": "",
          "legendFormat": "buffers",
          "refId": "F"
        },
        {
          "exemplar": true,
          "expr": "node_memory_Cached_bytes{instance=~\"$instance\"}",
          "hide": false,
          "interval": "",
          "legendFormat": "cached",
          "refId": "G"
        },
        {
          "exemplar": true,
          "expr": "node_memory_CommitLimit_bytes{instance=~\"$instance\"}",
          "hide": false,
          "interval": "",
          "legendFormat": "commitLimit",
          "refId": "H"
        },
        {
          "exemplar": true,
          "expr": "node_memory_Committed_AS_bytes{instance=~\"$instance\"}",
          "hide": false,
          "interval": "",
          "legendFormat": "commit As",
          "refId": "I"
        },
        {
          "exemplar": true,
          "expr": "node_memory_MemAvailable_bytes{instance=~\"$instance\"}",
          "hide": false,
          "interval": "",
          "legendFormat": "Available",
          "refId": "J"
        },
        {
          "exemplar": true,
          "expr": "node_memory_PageTables_bytes{instance=~\"$instance\"}",
          "hide": false,
          "interval": "",
          "legendFormat": "pageTable",
          "refId": "K"
        },
        {
          "exemplar": true,
          "expr": "node_memory_SwapFree_bytes{instance=~\"$instance\"}",
          "hide": false,
          "interval": "",
          "legendFormat": "swap free",
          "refId": "L"
        },
        {
          "exemplar": true,
          "expr": "node_memory_Unevictable_bytes{instance=~\"$instance\"}",
          "hide": false,
          "interval": "",
          "legendFormat": "unevictable",
          "refId": "M"
        },
        {
          "exemplar": true,
          "expr": "node_memory_Writeback_bytes{instance=~\"$instance\"}",
          "hide": false,
          "interval": "",
          "legendFormat": "writeback",
          "refId": "N"
        },
        {
          "exemplar": true,
          "expr": "node_memory_KernelStack_bytes{instance=~\"$instance\"}",
          "hide": false,
          "interval": "",
          "legendFormat": "kernel stack",
          "refId": "O"
        },
        {
          "exemplar": true,
          "expr": "node_memory_Inactive_bytes{instance=~\"$instance\"}",
          "hide": false,
          "interval": "",
          "legendFormat": "inactive ",
          "refId": "P"
        },
        {
          "exemplar": true,
          "expr": "node_memory_Inactive_file_bytes{instance=~\"$instance\"}",
          "hide": false,
          "interval": "",
          "legendFormat": "inactive  file",
          "refId": "Q"
        },
        {
          "exemplar": true,
          "expr": "node_memory_Active_file_bytes{instance=~\"$instance\"}",
          "hide": false,
          "interval": "",
          "legendFormat": "active  file",
          "refId": "R"
        }
      ],
      "thresholds": [],
      "timeFrom": null,
      "timeRegions": [],
      "timeShift": null,
      "title": "Memory",
      "tooltip": {
        "shared": true,
        "sort": 0,
        "value_type": "individual"
      },
      "type": "graph",
      "xaxis": {
        "buckets": null,
        "mode": "time",
        "name": null,
        "show": true,
        "values": []
      },
      "yaxes": [
        {
          "$$hashKey": "object:735",
          "format": "bytes",
          "label": null,
          "logBase": 1,
          "max": null,
          "min": null,
          "show": true
        },
        {
          "$$hashKey": "object:736",
          "format": "short",
          "label": null,
          "logBase": 1,
          "max": null,
          "min": null,
          "show": true
        }
      ],
      "yaxis": {
        "align": false,
        "alignLevel": null
      }
    },
    {
      "aliasColors": {},
      "bars": false,
      "dashLength": 10,
      "dashes": false,
      "datasource": null,
      "fieldConfig": {
        "defaults": {},
        "overrides": []
      },
      "fill": 1,
      "fillGradient": 0,
      "gridPos": {
        "h": 10,
        "w": 12,
        "x": 0,
        "y": 33
      },
      "hiddenSeries": false,
      "id": 29,
      "legend": {
        "avg": false,
        "current": false,
        "max": false,
        "min": false,
        "show": true,
        "total": false,
        "values": false
      },
      "lines": true,
      "linewidth": 2,
      "nullPointMode": "null",
      "options": {
        "alertThreshold": true
      },
      "percentage": false,
      "pluginVersion": "7.5.5",
      "pointradius": 2,
      "points": false,
      "renderer": "flot",
      "seriesOverrides": [],
      "spaceLength": 10,
      "stack": false,
      "steppedLine": false,
      "targets": [
        {
          "exemplar": true,
          "expr": "irate(node_vmstat_numa_foreign{instance=~\"$instance\"}[30s])",
          "hide": false,
          "interval": "",
          "legendFormat": "numa foreign",
          "refId": "A"
        },
        {
          "exemplar": true,
          "expr": "irate(node_vmstat_numa_hint_faults{instance=~\"$instance\"}[30s])",
          "hide": false,
          "interval": "",
          "legendFormat": "numa hint faults",
          "refId": "B"
        },
        {
          "exemplar": true,
          "expr": "irate(node_vmstat_numa_interleave{instance=~\"$instance\"}[30s])",
          "hide": false,
          "interval": "",
          "legendFormat": "numa interleave",
          "refId": "C"
        },
        {
          "exemplar": true,
          "expr": "irate(node_vmstat_numa_hit{instance=~\"$instance\"}[30s])",
          "hide": false,
          "interval": "",
          "legendFormat": "numa hit",
          "refId": "D"
        },
        {
          "exemplar": true,
          "expr": "irate(node_vmstat_numa_local{instance=~\"$instance\"}[30s])",
          "hide": false,
          "interval": "",
          "legendFormat": "numa local",
          "refId": "E"
        },
        {
          "exemplar": true,
          "expr": "irate(node_vmstat_numa_miss{instance=~\"$instance\"}[30s])",
          "hide": false,
          "interval": "",
          "legendFormat": "numa miss",
          "refId": "F"
        },
        {
          "exemplar": true,
          "expr": "irate(node_vmstat_numa_other{instance=~\"$instance\"}[30s])",
          "hide": false,
          "interval": "",
          "legendFormat": "numa other",
          "refId": "G"
        },
        {
          "exemplar": true,
          "expr": "irate(node_vmstat_numa_pages_migrated{instance=~\"$instance\"}[30s])",
          "hide": false,
          "interval": "",
          "legendFormat": "numa pages migrated",
          "refId": "H"
        },
        {
          "exemplar": true,
          "expr": "irate(node_vmstat_numa_pte_updates{instance=~\"$instance\"}[30s])",
          "hide": false,
          "interval": "",
          "legendFormat": "numa pte updates",
          "refId": "I"
        },
        {
          "exemplar": true,
          "expr": "irate(node_vmstat_numa_huge_pte_updates{instance=~\"$instance\"}[30s])",
          "hide": false,
          "interval": "",
          "legendFormat": "numa huge pte updates",
          "refId": "J"
        }
      ],
      "thresholds": [],
      "timeFrom": null,
      "timeRegions": [],
      "timeShift": null,
      "title": "vmstat numa",
      "tooltip": {
        "shared": true,
        "sort": 0,
        "value_type": "individual"
      },
      "type": "graph",
      "xaxis": {
        "buckets": null,
        "mode": "time",
        "name": null,
        "show": true,
        "values": []
      },
      "yaxes": [
        {
          "$$hashKey": "object:1216",
          "format": "short",
          "label": null,
          "logBase": 1,
          "max": null,
          "min": null,
          "show": true
        },
        {
          "$$hashKey": "object:1217",
          "format": "short",
          "label": null,
          "logBase": 1,
          "max": null,
          "min": null,
          "show": true
        }
      ],
      "yaxis": {
        "align": false,
        "alignLevel": null
      }
    },
    {
      "aliasColors": {},
      "bars": false,
      "dashLength": 10,
      "dashes": false,
      "datasource": null,
      "fieldConfig": {
        "defaults": {},
        "overrides": []
      },
      "fill": 1,
      "fillGradient": 0,
      "gridPos": {
        "h": 10,
        "w": 12,
        "x": 12,
        "y": 33
      },
      "hiddenSeries": false,
      "id": 30,
      "legend": {
        "avg": false,
        "current": false,
        "max": false,
        "min": false,
        "show": true,
        "total": false,
        "values": false
      },
      "lines": true,
      "linewidth": 2,
      "nullPointMode": "null",
      "options": {
        "alertThreshold": true
      },
      "percentage": false,
      "pluginVersion": "7.5.5",
      "pointradius": 2,
      "points": false,
      "renderer": "flot",
      "seriesOverrides": [],
      "spaceLength": 10,
      "stack": false,
      "steppedLine": false,
      "targets": [
        {
          "exemplar": true,
          "expr": "irate(node_vmstat_nr_active_file{instance=~\"$instance\"}[30s])",
          "interval": "",
          "legendFormat": "nr active file",
          "refId": "B"
        },
        {
          "exemplar": true,
          "expr": "irate(node_vmstat_nr_anon_transparent_hugepages{instance=~\"$instance\"}[30s])",
          "hide": false,
          "interval": "",
          "legendFormat": "nr anon transparent hugepages",
          "refId": "D"
        },
        {
          "exemplar": true,
          "expr": "irate(node_vmstat_nr_file_pages{instance=~\"$instance\"}[30s])",
          "hide": false,
          "interval": "",
          "legendFormat": "nr file pages",
          "refId": "J"
        },
        {
          "exemplar": true,
          "expr": "irate(node_vmstat_nr_inactive_anon{instance=~\"$instance\"}[30s])",
          "hide": false,
          "interval": "",
          "legendFormat": "nr inactive anon",
          "refId": "M"
        },
        {
          "exemplar": true,
          "expr": "irate(node_vmstat_nr_inactive_file{instance=~\"$instance\"}[30s])",
          "hide": false,
          "interval": "",
          "legendFormat": "nr inactive file",
          "refId": "N"
        },
        {
          "exemplar": true,
          "expr": "irate(node_vmstat_nr_kernel_stack{instance=~\"$instance\"}[30s])",
          "hide": false,
          "interval": "",
          "legendFormat": "nr kernel stack",
          "refId": "Q"
        },
        {
          "exemplar": true,
          "expr": "irate(node_vmstat_nr_mapped{instance=~\"$instance\"}[30s])",
          "hide": false,
          "interval": "",
          "legendFormat": "nr mapped",
          "refId": "R"
        },
        {
          "exemplar": true,
          "expr": "irate(node_vmstat_nr_page_table_pages{instance=~\"$instance\"}[30s])",
          "hide": false,
          "interval": "",
          "legendFormat": "nr page table pages",
          "refId": "T"
        },
        {
          "exemplar": true,
          "expr": "irate(node_vmstat_nr_shmem{instance=~\"$instance\"}[30s])",
          "hide": false,
          "interval": "",
          "legendFormat": "nr shmem",
          "refId": "U"
        },
        {
          "exemplar": true,
          "expr": "irate(node_vmstat_nr_slab_reclaimable{instance=~\"$instance\"}[30s])",
          "hide": false,
          "interval": "",
          "legendFormat": "nr slab reclaimable",
          "refId": "V"
        },
        {
          "exemplar": true,
          "expr": "irate(node_vmstat_nr_slab_unreclaimable{instance=~\"$instance\"}[30s])",
          "hide": false,
          "interval": "",
          "legendFormat": "nr slab unreclaimable",
          "refId": "W"
        },
        {
          "exemplar": true,
          "expr": "irate(node_vmstat_nr_vmscan_immediate_reclaim{instance=~\"$instance\"}[30s])",
          "hide": false,
          "interval": "",
          "legendFormat": "nr vmscan immediate reclaim",
          "refId": "Z"
        },
        {
          "exemplar": true,
          "expr": "irate(node_vmstat_nr_written{instance=~\"$instance\"}[30s])",
          "hide": false,
          "interval": "",
          "legendFormat": "nr written",
          "refId": "NA"
        }
      ],
      "thresholds": [],
      "timeFrom": null,
      "timeRegions": [],
      "timeShift": null,
      "title": "vmstat nr",
      "tooltip": {
        "shared": true,
        "sort": 0,
        "value_type": "individual"
      },
      "type": "graph",
      "xaxis": {
        "buckets": null,
        "mode": "time",
        "name": null,
        "show": true,
        "values": []
      },
      "yaxes": [
        {
          "$$hashKey": "object:1216",
          "format": "short",
          "label": null,
          "logBase": 1,
          "max": null,
          "min": null,
          "show": true
        },
        {
          "$$hashKey": "object:1217",
          "format": "short",
          "label": null,
          "logBase": 1,
          "max": null,
          "min": null,
          "show": true
        }
      ],
      "yaxis": {
        "align": false,
        "alignLevel": null
      }
    },
    {
      "aliasColors": {},
      "bars": false,
      "dashLength": 10,
      "dashes": false,
      "datasource": null,
      "fieldConfig": {
        "defaults": {},
        "overrides": []
      },
      "fill": 1,
      "fillGradient": 0,
      "gridPos": {
        "h": 11,
        "w": 12,
        "x": 0,
        "y": 43
      },
      "hiddenSeries": false,
      "id": 23,
      "legend": {
        "avg": false,
        "current": false,
        "max": false,
        "min": false,
        "show": true,
        "total": false,
        "values": false
      },
      "lines": true,
      "linewidth": 2,
      "nullPointMode": "null",
      "options": {
        "alertThreshold": true
      },
      "percentage": false,
      "pluginVersion": "7.5.5",
      "pointradius": 2,
      "points": false,
      "renderer": "flot",
      "seriesOverrides": [],
      "spaceLength": 10,
      "stack": false,
      "steppedLine": false,
      "targets": [
        {
          "exemplar": true,
          "expr": "rate(node_vmstat_pgfault{instance=~\"$instance\"}[1m])",
          "hide": false,
          "interval": "",
          "legendFormat": "page fault",
          "refId": "B"
        },
        {
          "exemplar": true,
          "expr": "rate(node_vmstat_slabs_scanned{instance=~\"$instance\"}[1m])",
          "hide": false,
          "interval": "",
          "legendFormat": "slabs scanned",
          "refId": "D"
        },
        {
          "exemplar": true,
          "expr": "rate(node_vmstat_slabs_scanned{instance=~\"$instance\"}[1m])",
          "hide": false,
          "interval": "",
          "legendFormat": "slabs scanned",
          "refId": "J"
        },
        {
          "exemplar": true,
          "expr": "rate(node_vmstat_pgrefill_normal{instance=~\"$instance\"}[1m])",
          "hide": false,
          "interval": "",
          "legendFormat": "page refill normal",
          "refId": "K"
        },
        {
          "exemplar": true,
          "expr": "rate(node_vmstat_pgmigrate_success{instance=~\"$instance\"}[1m])",
          "hide": false,
          "interval": "",
          "legendFormat": "page migrate success",
          "refId": "L"
        },
        {
          "exemplar": true,
          "expr": "rate(node_vmstat_pgpgin{instance=~\"$instance\"}[1m])",
          "hide": false,
          "interval": "",
          "legendFormat": "page in",
          "refId": "M"
        },
        {
          "exemplar": true,
          "expr": "rate(node_vmstat_pgpgout{instance=~\"$instance\"}[1m])",
          "hide": false,
          "interval": "",
          "legendFormat": "page out",
          "refId": "N"
        },
        {
          "exemplar": true,
          "expr": "rate(node_vmstat_pgrotated{instance=~\"$instance\"}[1m])",
          "hide": false,
          "interval": "",
          "legendFormat": "page rotated",
          "refId": "O"
        },
        {
          "exemplar": true,
          "expr": "rate(node_vmstat_pginodesteal{instance=~\"$instance\"}[1m])",
          "hide": false,
          "interval": "",
          "legendFormat": "page inode steal",
          "refId": "P"
        },
        {
          "exemplar": true,
          "expr": "rate(node_vmstat_pgactivate{instance=~\"$instance\"}[1m])",
          "hide": false,
          "interval": "",
          "legendFormat": "page activate",
          "refId": "Q"
        },
        {
          "exemplar": true,
          "expr": "rate(node_vmstat_pgmigrate_fail{instance=~\"$instance\"}[1m])",
          "hide": false,
          "interval": "",
          "legendFormat": "page migrate fail",
          "refId": "R"
        },
        {
          "exemplar": true,
          "expr": "rate(node_vmstat_pgalloc_normal{instance=~\"$instance\"}[1m])",
          "hide": false,
          "interval": "",
          "legendFormat": "page alloc normal",
          "refId": "S"
        },
        {
          "exemplar": true,
          "expr": "rate(node_vmstat_pageoutrun{instance=~\"$instance\"}[1m])",
          "hide": false,
          "interval": "",
          "legendFormat": "page out run",
          "refId": "U"
        },
        {
          "exemplar": true,
          "expr": "rate(node_vmstat_pgdeactivate{instance=~\"$instance\"}[1m])",
          "hide": false,
          "interval": "",
          "legendFormat": "page deactivate",
          "refId": "A"
        },
        {
          "exemplar": true,
          "expr": "rate(node_vmstat_pgfree{instance=~\"$instance\"}[1m])",
          "hide": false,
          "interval": "",
          "legendFormat": "page free",
          "refId": "C"
        },
        {
          "exemplar": true,
          "expr": "rate(node_vmstat_pginodesteal{instance=~\"$instance\"}[1m])",
          "hide": false,
          "interval": "",
          "legendFormat": "page inode steal",
          "refId": "F"
        }
      ],
      "thresholds": [],
      "timeFrom": null,
      "timeRegions": [],
      "timeShift": null,
      "title": "vmstat pg",
      "tooltip": {
        "shared": true,
        "sort": 0,
        "value_type": "individual"
      },
      "type": "graph",
      "xaxis": {
        "buckets": null,
        "mode": "time",
        "name": null,
        "show": true,
        "values": []
      },
      "yaxes": [
        {
          "$$hashKey": "object:735",
          "format": "short",
          "label": null,
          "logBase": 1,
          "max": null,
          "min": null,
          "show": true
        },
        {
          "$$hashKey": "object:736",
          "format": "short",
          "label": null,
          "logBase": 1,
          "max": null,
          "min": null,
          "show": true
        }
      ],
      "yaxis": {
        "align": false,
        "alignLevel": null
      }
    },
    {
      "aliasColors": {},
      "bars": false,
      "dashLength": 10,
      "dashes": false,
      "datasource": null,
      "fieldConfig": {
        "defaults": {},
        "overrides": []
      },
      "fill": 1,
      "fillGradient": 0,
      "gridPos": {
        "h": 11,
        "w": 12,
        "x": 12,
        "y": 43
      },
      "hiddenSeries": false,
      "id": 42,
      "legend": {
        "avg": false,
        "current": false,
        "max": false,
        "min": false,
        "show": true,
        "total": false,
        "values": false
      },
      "lines": true,
      "linewidth": 2,
      "nullPointMode": "null",
      "options": {
        "alertThreshold": true
      },
      "percentage": false,
      "pluginVersion": "7.5.5",
      "pointradius": 2,
      "points": false,
      "renderer": "flot",
      "seriesOverrides": [],
      "spaceLength": 10,
      "stack": false,
      "steppedLine": false,
      "targets": [
        {
          "exemplar": true,
          "expr": "rate(node_vmstat_allocstall{instance=~\"$instance\"}[1m])",
          "hide": false,
          "interval": "",
          "legendFormat": "allocstall",
          "refId": "A"
        },
        {
          "exemplar": true,
          "expr": "rate(node_vmstat_slabs_scanned{instance=~\"$instance\"}[1m])",
          "hide": false,
          "interval": "",
          "legendFormat": "slabs scanned",
          "refId": "D"
        },
        {
          "exemplar": true,
          "expr": "rate(node_vmstat_workingset_activate{instance=~\"$instance\"}[1m])",
          "hide": false,
          "interval": "",
          "legendFormat": "workingset activate",
          "refId": "E"
        },
        {
          "exemplar": true,
          "expr": "rate(node_vmstat_drop_pagecache{instance=~\"$instance\"}[1m])",
          "hide": false,
          "interval": "",
          "legendFormat": "drop pagecache",
          "refId": "G"
        },
        {
          "exemplar": true,
          "expr": "rate(node_vmstat_pgsteal_kswapd_normal{instance=~\"$instance\"}[1m])",
          "hide": false,
          "interval": "",
          "legendFormat": "pgsteal kswapd normal",
          "refId": "B"
        },
        {
          "exemplar": true,
          "expr": "rate(node_vmstat_pgsteal_direct_normal{instance=~\"$instance\"}[1m])",
          "hide": false,
          "interval": "",
          "legendFormat": "pgsteal direct normal",
          "refId": "F"
        },
        {
          "exemplar": true,
          "expr": "rate(node_vmstat_pgscan_direct_normal{instance=~\"$instance\"}[1m])",
          "hide": false,
          "interval": "",
          "legendFormat": "pgscan direct normal",
          "refId": "C"
        },
        {
          "exemplar": true,
          "expr": "rate(node_vmstat_pgscan_kswapd_normal{instance=~\"$instance\"}[1m])",
          "hide": false,
          "interval": "",
          "legendFormat": "pgscan kswapd normal",
          "refId": "H"
        }
      ],
      "thresholds": [],
      "timeFrom": null,
      "timeRegions": [],
      "timeShift": null,
      "title": "vmstat misc",
      "tooltip": {
        "shared": true,
        "sort": 0,
        "value_type": "individual"
      },
      "type": "graph",
      "xaxis": {
        "buckets": null,
        "mode": "time",
        "name": null,
        "show": true,
        "values": []
      },
      "yaxes": [
        {
          "$$hashKey": "object:735",
          "format": "short",
          "label": null,
          "logBase": 1,
          "max": null,
          "min": null,
          "show": true
        },
        {
          "$$hashKey": "object:736",
          "format": "short",
          "label": null,
          "logBase": 1,
          "max": null,
          "min": null,
          "show": true
        }
      ],
      "yaxis": {
        "align": false,
        "alignLevel": null
      }
    },
    {
      "aliasColors": {},
      "bars": false,
      "dashLength": 10,
      "dashes": false,
      "datasource": null,
      "fieldConfig": {
        "defaults": {},
        "overrides": []
      },
      "fill": 1,
      "fillGradient": 0,
      "gridPos": {
        "h": 8,
        "w": 12,
        "x": 0,
        "y": 54
      },
      "hiddenSeries": false,
      "id": 35,
      "legend": {
        "avg": false,
        "current": false,
        "max": false,
        "min": false,
        "show": true,
        "total": false,
        "values": false
      },
      "lines": true,
      "linewidth": 2,
      "nullPointMode": "null",
      "options": {
        "alertThreshold": true
      },
      "percentage": false,
      "pluginVersion": "7.5.5",
      "pointradius": 2,
      "points": false,
      "renderer": "flot",
      "seriesOverrides": [
        {
          "alias": "nr dirty background threshold",
          "yaxis": 2
        },
        {
          "alias": "nr dirty threshold",
          "yaxis": 2
        }
      ],
      "spaceLength": 10,
      "stack": false,
      "steppedLine": false,
      "targets": [
        {
          "exemplar": true,
          "expr": "irate(node_vmstat_kswapd_high_wmark_hit_quickly{instance=~\"$instance\"}[30s])",
          "interval": "",
          "legendFormat": "kswapd high wmark hit quickly",
          "refId": "A"
        },
        {
          "exemplar": true,
          "expr": "irate(node_vmstat_kswapd_inodesteal{instance=~\"$instance\"}[30s])",
          "interval": "",
          "legendFormat": "kswapd inodesteal",
          "refId": "B"
        },
        {
          "exemplar": true,
          "expr": "irate(node_vmstat_kswapd_low_wmark_hit_quickly{instance=~\"$instance\"}[30s])",
          "hide": false,
          "interval": "",
          "legendFormat": "kswaped low wmark hit quickly",
          "refId": "C"
        }
      ],
      "thresholds": [],
      "timeFrom": null,
      "timeRegions": [],
      "timeShift": null,
      "title": "vmstat kswapd",
      "tooltip": {
        "shared": true,
        "sort": 0,
        "value_type": "individual"
      },
      "type": "graph",
      "xaxis": {
        "buckets": null,
        "mode": "time",
        "name": null,
        "show": true,
        "values": []
      },
      "yaxes": [
        {
          "$$hashKey": "object:1216",
          "format": "short",
          "label": null,
          "logBase": 1,
          "max": null,
          "min": null,
          "show": true
        },
        {
          "$$hashKey": "object:1217",
          "format": "short",
          "label": null,
          "logBase": 1,
          "max": null,
          "min": null,
          "show": true
        }
      ],
      "yaxis": {
        "align": false,
        "alignLevel": null
      }
    },
    {
      "aliasColors": {},
      "bars": false,
      "dashLength": 10,
      "dashes": false,
      "datasource": null,
      "fieldConfig": {
        "defaults": {},
        "overrides": []
      },
      "fill": 1,
      "fillGradient": 0,
      "gridPos": {
        "h": 11,
        "w": 12,
        "x": 12,
        "y": 54
      },
      "hiddenSeries": false,
      "id": 33,
      "legend": {
        "avg": false,
        "current": false,
        "max": false,
        "min": false,
        "show": true,
        "total": false,
        "values": false
      },
      "lines": true,
      "linewidth": 2,
      "nullPointMode": "null",
      "options": {
        "alertThreshold": true
      },
      "percentage": false,
      "pluginVersion": "7.5.5",
      "pointradius": 2,
      "points": false,
      "renderer": "flot",
      "seriesOverrides": [
        {
          "alias": "nr free pages",
          "yaxis": 1
        }
      ],
      "spaceLength": 10,
      "stack": false,
      "steppedLine": false,
      "targets": [
        {
          "exemplar": true,
          "expr": "irate(node_vmstat_nr_active_anon{instance=~\"$instance\"}[30s])",
          "interval": "",
          "legendFormat": "nr active anon",
          "refId": "A"
        },
        {
          "exemplar": true,
          "expr": "irate(node_vmstat_nr_anon_pages{instance=~\"$instance\"}[30s])",
          "interval": "",
          "legendFormat": "nr anon pages",
          "refId": "B"
        },
        {
          "exemplar": true,
          "expr": "irate(node_vmstat_nr_free_pages{instance=~\"$instance\"}[30s])",
          "hide": false,
          "interval": "",
          "legendFormat": "nr free pages",
          "refId": "C"
        }
      ],
      "thresholds": [],
      "timeFrom": null,
      "timeRegions": [],
      "timeShift": null,
      "title": "vmstat nr active anon/anon pages",
      "tooltip": {
        "shared": true,
        "sort": 0,
        "value_type": "individual"
      },
      "type": "graph",
      "xaxis": {
        "buckets": null,
        "mode": "time",
        "name": null,
        "show": true,
        "values": []
      },
      "yaxes": [
        {
          "$$hashKey": "object:1216",
          "format": "short",
          "label": null,
          "logBase": 1,
          "max": null,
          "min": null,
          "show": true
        },
        {
          "$$hashKey": "object:1217",
          "format": "short",
          "label": null,
          "logBase": 1,
          "max": null,
          "min": null,
          "show": true
        }
      ],
      "yaxis": {
        "align": false,
        "alignLevel": null
      }
    },
    {
      "aliasColors": {},
      "bars": false,
      "dashLength": 10,
      "dashes": false,
      "datasource": null,
      "fieldConfig": {
        "defaults": {},
        "overrides": []
      },
      "fill": 1,
      "fillGradient": 0,
      "gridPos": {
        "h": 11,
        "w": 12,
        "x": 0,
        "y": 62
      },
      "hiddenSeries": false,
      "id": 32,
      "legend": {
        "avg": false,
        "current": false,
        "max": false,
        "min": false,
        "show": true,
        "total": false,
        "values": false
      },
      "lines": true,
      "linewidth": 2,
      "nullPointMode": "null",
      "options": {
        "alertThreshold": true
      },
      "percentage": false,
      "pluginVersion": "7.5.5",
      "pointradius": 2,
      "points": false,
      "renderer": "flot",
      "seriesOverrides": [
        {
          "alias": "nr dirty background threshold",
          "yaxis": 2
        },
        {
          "alias": "nr dirty threshold",
          "yaxis": 2
        }
      ],
      "spaceLength": 10,
      "stack": false,
      "steppedLine": false,
      "targets": [
        {
          "exemplar": true,
          "expr": "irate(node_vmstat_nr_dirtied{instance=~\"$instance\"}[30s])",
          "interval": "",
          "legendFormat": "nr dirtied",
          "refId": "A"
        },
        {
          "exemplar": true,
          "expr": "irate(node_vmstat_nr_dirty{instance=~\"$instance\"}[30s])",
          "interval": "",
          "legendFormat": "nr dirty",
          "refId": "B"
        },
        {
          "exemplar": true,
          "expr": "irate(node_vmstat_nr_dirty_background_threshold{instance=~\"$instance\"}[30s])",
          "hide": false,
          "interval": "",
          "legendFormat": "nr dirty background threshold",
          "refId": "C"
        },
        {
          "exemplar": true,
          "expr": "irate(node_vmstat_nr_dirty_threshold{instance=~\"$instance\"}[30s])",
          "hide": false,
          "interval": "",
          "legendFormat": "nr dirty threshold",
          "refId": "D"
        }
      ],
      "thresholds": [],
      "timeFrom": null,
      "timeRegions": [],
      "timeShift": null,
      "title": "vmstat nr dirty",
      "tooltip": {
        "shared": true,
        "sort": 0,
        "value_type": "individual"
      },
      "type": "graph",
      "xaxis": {
        "buckets": null,
        "mode": "time",
        "name": null,
        "show": true,
        "values": []
      },
      "yaxes": [
        {
          "$$hashKey": "object:1216",
          "format": "short",
          "label": null,
          "logBase": 1,
          "max": null,
          "min": null,
          "show": true
        },
        {
          "$$hashKey": "object:1217",
          "format": "short",
          "label": null,
          "logBase": 1,
          "max": null,
          "min": null,
          "show": true
        }
      ],
      "yaxis": {
        "align": false,
        "alignLevel": null
      }
    },
    {
      "aliasColors": {},
      "bars": false,
      "dashLength": 10,
      "dashes": false,
      "datasource": null,
      "fieldConfig": {
        "defaults": {},
        "overrides": []
      },
      "fill": 1,
      "fillGradient": 0,
      "gridPos": {
        "h": 8,
        "w": 12,
        "x": 12,
        "y": 65
      },
      "hiddenSeries": false,
      "id": 34,
      "legend": {
        "avg": false,
        "current": false,
        "max": false,
        "min": false,
        "show": true,
        "total": false,
        "values": false
      },
      "lines": true,
      "linewidth": 2,
      "nullPointMode": "null",
      "options": {
        "alertThreshold": true
      },
      "percentage": false,
      "pluginVersion": "7.5.5",
      "pointradius": 2,
      "points": false,
      "renderer": "flot",
      "seriesOverrides": [
        {
          "alias": "nr dirty background threshold",
          "yaxis": 2
        },
        {
          "alias": "nr dirty threshold",
          "yaxis": 2
        }
      ],
      "spaceLength": 10,
      "stack": false,
      "steppedLine": false,
      "targets": [
        {
          "exemplar": true,
          "expr": "irate(node_vmstat_compact_fail{instance=~\"$instance\"}[30s])",
          "interval": "",
          "legendFormat": "compact fail",
          "refId": "A"
        },
        {
          "exemplar": true,
          "expr": "irate(node_vmstat_compact_free_scanned{instance=~\"$instance\"}[30s])",
          "interval": "",
          "legendFormat": "compact free scanned",
          "refId": "B"
        },
        {
          "exemplar": true,
          "expr": "irate(node_vmstat_compact_isolated{instance=~\"$instance\"}[30s])",
          "hide": false,
          "interval": "",
          "legendFormat": "compact isolated",
          "refId": "C"
        },
        {
          "exemplar": true,
          "expr": "irate(node_vmstat_compact_migrate_scanned{instance=~\"$instance\"}[30s])",
          "hide": false,
          "interval": "",
          "legendFormat": "compact migrate scanned",
          "refId": "D"
        },
        {
          "exemplar": true,
          "expr": "irate(node_vmstat_compact_stall{instance=~\"$instance\"}[30s])",
          "hide": false,
          "interval": "",
          "legendFormat": "compact stall",
          "refId": "E"
        },
        {
          "exemplar": true,
          "expr": "irate(node_vmstat_compact_success{instance=~\"$instance\"}[30s])",
          "hide": false,
          "interval": "",
          "legendFormat": "compact success",
          "refId": "F"
        }
      ],
      "thresholds": [],
      "timeFrom": null,
      "timeRegions": [],
      "timeShift": null,
      "title": "vmstat compact",
      "tooltip": {
        "shared": true,
        "sort": 0,
        "value_type": "individual"
      },
      "type": "graph",
      "xaxis": {
        "buckets": null,
        "mode": "time",
        "name": null,
        "show": true,
        "values": []
      },
      "yaxes": [
        {
          "$$hashKey": "object:1216",
          "format": "short",
          "label": null,
          "logBase": 1,
          "max": null,
          "min": null,
          "show": true
        },
        {
          "$$hashKey": "object:1217",
          "format": "short",
          "label": null,
          "logBase": 1,
          "max": null,
          "min": null,
          "show": true
        }
      ],
      "yaxis": {
        "align": false,
        "alignLevel": null
      }
    },
    {
      "aliasColors": {},
      "bars": false,
      "dashLength": 10,
      "dashes": false,
      "datasource": null,
      "fieldConfig": {
        "defaults": {},
        "overrides": []
      },
      "fill": 1,
      "fillGradient": 0,
      "gridPos": {
        "h": 10,
        "w": 12,
        "x": 0,
        "y": 73
      },
      "hiddenSeries": false,
      "id": 31,
      "legend": {
        "avg": false,
        "current": false,
        "max": false,
        "min": false,
        "show": true,
        "total": false,
        "values": false
      },
      "lines": true,
      "linewidth": 2,
      "nullPointMode": "null",
      "options": {
        "alertThreshold": true
      },
      "percentage": false,
      "pluginVersion": "7.5.5",
      "pointradius": 2,
      "points": false,
      "renderer": "flot",
      "seriesOverrides": [],
      "spaceLength": 10,
      "stack": false,
      "steppedLine": false,
      "targets": [
        {
          "exemplar": true,
          "expr": "irate(node_vmstat_nr_anon_transparent_hugepages{instance=~\"$instance\"}[1m])",
          "hide": false,
          "interval": "",
          "legendFormat": "nr anon transparent hugepages",
          "refId": "D"
        },
        {
          "exemplar": true,
          "expr": "irate(node_vmstat_nr_bounce{instance=~\"$instance\"}[1m])",
          "hide": false,
          "interval": "",
          "legendFormat": "nr bounce",
          "refId": "E"
        },
        {
          "exemplar": true,
          "expr": "irate(node_vmstat_nr_free_cma{instance=~\"$instance\"}[1m])",
          "hide": false,
          "interval": "",
          "legendFormat": "nr free cma",
          "refId": "K"
        },
        {
          "exemplar": true,
          "expr": "irate(node_vmstat_nr_isolated_anon{instance=~\"$instance\"}[1m])",
          "hide": false,
          "interval": "",
          "legendFormat": "nr isolated anon",
          "refId": "O"
        },
        {
          "exemplar": true,
          "expr": "irate(node_vmstat_nr_isolated_file{instance=~\"$instance\"}[1m])",
          "hide": false,
          "interval": "",
          "legendFormat": "nr isolated file",
          "refId": "P"
        },
        {
          "exemplar": true,
          "expr": "irate(node_vmstat_nr_mlock{instance=~\"$instance\"}[1m])",
          "hide": false,
          "interval": "",
          "legendFormat": "nr mlock",
          "refId": "S"
        },
        {
          "exemplar": true,
          "expr": "irate(node_vmstat_nr_unevictable{instance=~\"$instance\"}[30s])",
          "hide": false,
          "interval": "",
          "legendFormat": "nr unevictable",
          "refId": "X"
        },
        {
          "exemplar": true,
          "expr": "irate(node_vmstat_nr_unstable{instance=~\"$instance\"}[30s])",
          "hide": false,
          "interval": "",
          "legendFormat": "nr unstable",
          "refId": "Y"
        },
        {
          "exemplar": true,
          "expr": "irate(node_vmstat_nr_writeback{instance=~\"$instance\"}[30s])",
          "hide": false,
          "interval": "",
          "legendFormat": "nr writeback",
          "refId": "NA"
        }
      ],
      "thresholds": [],
      "timeFrom": null,
      "timeRegions": [],
      "timeShift": null,
      "title": "vmstat nr (often 0)",
      "tooltip": {
        "shared": true,
        "sort": 0,
        "value_type": "individual"
      },
      "type": "graph",
      "xaxis": {
        "buckets": null,
        "mode": "time",
        "name": null,
        "show": true,
        "values": []
      },
      "yaxes": [
        {
          "$$hashKey": "object:1216",
          "format": "short",
          "label": null,
          "logBase": 1,
          "max": null,
          "min": null,
          "show": true
        },
        {
          "$$hashKey": "object:1217",
          "format": "short",
          "label": null,
          "logBase": 1,
          "max": null,
          "min": null,
          "show": true
        }
      ],
      "yaxis": {
        "align": false,
        "alignLevel": null
      }
    },
    {
      "collapsed": false,
      "datasource": null,
      "gridPos": {
        "h": 1,
        "w": 24,
        "x": 0,
        "y": 83
      },
      "id": 41,
      "panels": [],
      "title": "Disk",
      "type": "row"
    },
    {
      "aliasColors": {},
      "bars": false,
      "dashLength": 10,
      "dashes": false,
      "datasource": null,
      "fieldConfig": {
        "defaults": {},
        "overrides": []
      },
      "fill": 1,
      "fillGradient": 0,
      "gridPos": {
        "h": 8,
        "w": 12,
        "x": 0,
        "y": 84
      },
      "hiddenSeries": false,
      "id": 10,
      "legend": {
        "avg": false,
        "current": false,
        "max": false,
        "min": false,
        "show": true,
        "total": false,
        "values": false
      },
      "lines": true,
      "linewidth": 2,
      "nullPointMode": "null",
      "options": {
        "alertThreshold": true
      },
      "percentage": false,
      "pluginVersion": "7.5.5",
      "pointradius": 2,
      "points": false,
      "renderer": "flot",
      "seriesOverrides": [],
      "spaceLength": 10,
      "stack": false,
      "steppedLine": false,
      "targets": [
        {
          "expr": "irate(node_disk_reads_completed_total{instance=~\"$instance\", device=\"$device\"}[30s])",
          "interval": "",
          "legendFormat": "{{device}}_reads",
          "refId": "A"
        },
        {
          "expr": "irate(node_disk_writes_completed_total{instance=~\"$instance\", device=\"$device\"}[30s])",
          "interval": "",
          "legendFormat": "{{device}}_writes",
          "refId": "B"
        }
      ],
      "thresholds": [],
      "timeFrom": null,
      "timeRegions": [],
      "timeShift": null,
      "title": "Disk IOPS",
      "tooltip": {
        "shared": true,
        "sort": 0,
        "value_type": "individual"
      },
      "type": "graph",
      "xaxis": {
        "buckets": null,
        "mode": "time",
        "name": null,
        "show": true,
        "values": []
      },
      "yaxes": [
        {
          "$$hashKey": "object:1216",
          "format": "short",
          "label": null,
          "logBase": 1,
          "max": null,
          "min": null,
          "show": true
        },
        {
          "$$hashKey": "object:1217",
          "format": "short",
          "label": null,
          "logBase": 1,
          "max": null,
          "min": null,
          "show": true
        }
      ],
      "yaxis": {
        "align": false,
        "alignLevel": null
      }
    },
    {
      "aliasColors": {},
      "bars": false,
      "dashLength": 10,
      "dashes": false,
      "datasource": null,
      "fieldConfig": {
        "defaults": {},
        "overrides": []
      },
      "fill": 1,
      "fillGradient": 0,
      "gridPos": {
        "h": 8,
        "w": 12,
        "x": 12,
        "y": 84
      },
      "hiddenSeries": false,
      "id": 15,
      "legend": {
        "avg": false,
        "current": false,
        "max": false,
        "min": false,
        "show": true,
        "total": false,
        "values": false
      },
      "lines": true,
      "linewidth": 2,
      "nullPointMode": "null",
      "options": {
        "alertThreshold": true
      },
      "percentage": false,
      "pluginVersion": "7.5.5",
      "pointradius": 2,
      "points": false,
      "renderer": "flot",
      "seriesOverrides": [],
      "spaceLength": 10,
      "stack": false,
      "steppedLine": false,
      "targets": [
        {
          "expr": "irate(node_disk_read_bytes_total{instance=~\"$instance\", device=\"$device\"}[30s])",
          "interval": "",
          "legendFormat": "{{device}}_reads",
          "refId": "A"
        },
        {
          "expr": "irate(node_disk_written_bytes_total{instance=~\"$instance\", device=\"$device\"}[30s])",
          "interval": "",
          "legendFormat": "{{device}}_writes",
          "refId": "B"
        }
      ],
      "thresholds": [],
      "timeFrom": null,
      "timeRegions": [],
      "timeShift": null,
      "title": "Disk Throughput",
      "tooltip": {
        "shared": true,
        "sort": 0,
        "value_type": "individual"
      },
      "type": "graph",
      "xaxis": {
        "buckets": null,
        "mode": "time",
        "name": null,
        "show": true,
        "values": []
      },
      "yaxes": [
        {
          "$$hashKey": "object:1216",
          "format": "binBps",
          "label": null,
          "logBase": 1,
          "max": null,
          "min": null,
          "show": true
        },
        {
          "$$hashKey": "object:1217",
          "format": "short",
          "label": null,
          "logBase": 1,
          "max": null,
          "min": null,
          "show": true
        }
      ],
      "yaxis": {
        "align": false,
        "alignLevel": null
      }
    },
    {
      "aliasColors": {},
      "bars": false,
      "dashLength": 10,
      "dashes": false,
      "datasource": null,
      "fieldConfig": {
        "defaults": {},
        "overrides": []
      },
      "fill": 1,
      "fillGradient": 0,
      "gridPos": {
        "h": 7,
        "w": 6,
        "x": 0,
        "y": 92
      },
      "hiddenSeries": false,
      "id": 6,
      "legend": {
        "avg": false,
        "current": false,
        "max": false,
        "min": false,
        "show": true,
        "total": false,
        "values": false
      },
      "lines": true,
      "linewidth": 2,
      "nullPointMode": "null",
      "options": {
        "alertThreshold": true
      },
      "percentage": false,
      "pluginVersion": "7.5.5",
      "pointradius": 2,
      "points": false,
      "renderer": "flot",
      "seriesOverrides": [],
      "spaceLength": 10,
      "stack": false,
      "steppedLine": false,
      "targets": [
        {
          "expr": "100 - 100 * (node_filesystem_avail_bytes{instance=~\"$instance\", device=\"/dev/$device\"} / node_filesystem_size_bytes{instance=~\"$instance\", device=\"/dev/$device\"})",
          "interval": "",
          "legendFormat": "{{ device }}",
          "refId": "A"
        }
      ],
      "thresholds": [],
      "timeFrom": null,
      "timeRegions": [],
      "timeShift": null,
      "title": "Disk Space Used",
      "tooltip": {
        "shared": true,
        "sort": 0,
        "value_type": "individual"
      },
      "type": "graph",
      "xaxis": {
        "buckets": null,
        "mode": "time",
        "name": null,
        "show": true,
        "values": []
      },
      "yaxes": [
        {
          "$$hashKey": "object:883",
          "format": "percent",
          "label": null,
          "logBase": 1,
          "max": null,
          "min": null,
          "show": true
        },
        {
          "$$hashKey": "object:884",
          "format": "short",
          "label": null,
          "logBase": 1,
          "max": null,
          "min": null,
          "show": true
        }
      ],
      "yaxis": {
        "align": false,
        "alignLevel": null
      }
    },
    {
      "aliasColors": {},
      "bars": false,
      "dashLength": 10,
      "dashes": false,
      "datasource": null,
      "fieldConfig": {
        "defaults": {},
        "overrides": []
      },
      "fill": 1,
      "fillGradient": 0,
      "gridPos": {
        "h": 7,
        "w": 6,
        "x": 6,
        "y": 92
      },
      "hiddenSeries": false,
      "id": 8,
      "legend": {
        "avg": false,
        "current": false,
        "max": false,
        "min": false,
        "show": true,
        "total": false,
        "values": false
      },
      "lines": true,
      "linewidth": 2,
      "nullPointMode": "null",
      "options": {
        "alertThreshold": true
      },
      "percentage": false,
      "pluginVersion": "7.5.5",
      "pointradius": 2,
      "points": false,
      "renderer": "flot",
      "seriesOverrides": [],
      "spaceLength": 10,
      "stack": false,
      "steppedLine": false,
      "targets": [
        {
          "expr": "irate(node_disk_io_time_seconds_total{instance=~\"$instance\", device=\"$device\"}[30s])",
          "interval": "",
          "legendFormat": "{{ device }}",
          "refId": "A"
        }
      ],
      "thresholds": [],
      "timeFrom": null,
      "timeRegions": [],
      "timeShift": null,
      "title": "Disk Util",
      "tooltip": {
        "shared": true,
        "sort": 0,
        "value_type": "individual"
      },
      "type": "graph",
      "xaxis": {
        "buckets": null,
        "mode": "time",
        "name": null,
        "show": true,
        "values": []
      },
      "yaxes": [
        {
          "$$hashKey": "object:1027",
          "format": "percent",
          "label": null,
          "logBase": 1,
          "max": null,
          "min": null,
          "show": true
        },
        {
          "$$hashKey": "object:1028",
          "format": "short",
          "label": null,
          "logBase": 1,
          "max": null,
          "min": null,
          "show": true
        }
      ],
      "yaxis": {
        "align": false,
        "alignLevel": null
      }
    },
    {
      "aliasColors": {},
      "bars": false,
      "dashLength": 10,
      "dashes": false,
      "datasource": null,
      "fieldConfig": {
        "defaults": {},
        "overrides": []
      },
      "fill": 1,
      "fillGradient": 0,
      "gridPos": {
        "h": 8,
        "w": 12,
        "x": 0,
        "y": 99
      },
      "hiddenSeries": false,
      "id": 12,
      "legend": {
        "avg": false,
        "current": false,
        "max": false,
        "min": false,
        "show": true,
        "total": false,
        "values": false
      },
      "lines": true,
      "linewidth": 2,
      "nullPointMode": "null",
      "options": {
        "alertThreshold": true
      },
      "percentage": false,
      "pluginVersion": "7.5.5",
      "pointradius": 2,
      "points": false,
      "renderer": "flot",
      "seriesOverrides": [
        {
          "alias": "fd rate",
          "yaxis": 2
        }
      ],
      "spaceLength": 10,
      "stack": false,
      "steppedLine": false,
      "targets": [
        {
          "expr": "node_filefd_allocated{instance=~\"$instance\"}",
          "interval": "",
          "legendFormat": "fd allocated",
          "refId": "A"
        },
        {
          "exemplar": true,
          "expr": "rate(node_filefd_allocated{instance=~\"$instance\"}[30s])",
          "hide": false,
          "interval": "",
          "legendFormat": "fd rate",
          "refId": "B"
        }
      ],
      "thresholds": [],
      "timeFrom": null,
      "timeRegions": [],
      "timeShift": null,
      "title": "FD Count",
      "tooltip": {
        "shared": true,
        "sort": 0,
        "value_type": "individual"
      },
      "type": "graph",
      "xaxis": {
        "buckets": null,
        "mode": "time",
        "name": null,
        "show": true,
        "values": []
      },
      "yaxes": [
        {
          "$$hashKey": "object:1273",
          "format": "short",
          "label": null,
          "logBase": 1,
          "max": null,
          "min": null,
          "show": true
        },
        {
          "$$hashKey": "object:1274",
          "format": "short",
          "label": null,
          "logBase": 1,
          "max": null,
          "min": null,
          "show": true
        }
      ],
      "yaxis": {
        "align": false,
        "alignLevel": null
      }
    },
    {
      "collapsed": true,
      "datasource": null,
      "gridPos": {
        "h": 1,
        "w": 24,
        "x": 0,
        "y": 107
      },
      "id": 39,
      "panels": [
        {
          "aliasColors": {},
          "bars": false,
          "dashLength": 10,
          "dashes": false,
          "datasource": null,
          "fieldConfig": {
            "defaults": {},
            "overrides": []
          },
          "fill": 1,
          "fillGradient": 0,
          "gridPos": {
            "h": 8,
            "w": 12,
            "x": 0,
            "y": 65
          },
          "hiddenSeries": false,
          "id": 18,
          "legend": {
            "avg": false,
            "current": false,
            "max": false,
            "min": false,
            "show": true,
            "total": false,
            "values": false
          },
          "lines": true,
          "linewidth": 2,
          "nullPointMode": "null",
          "options": {
            "alertThreshold": true
          },
          "percentage": false,
          "pluginVersion": "7.5.5",
          "pointradius": 2,
          "points": false,
          "renderer": "flot",
          "seriesOverrides": [
            {
              "alias": "bond1_in per packets",
              "yaxis": 2
            },
            {
              "alias": "bond1_out per packets",
              "yaxis": 2
            }
          ],
          "spaceLength": 10,
          "stack": false,
          "steppedLine": false,
          "targets": [
            {
              "expr": "irate(node_network_receive_bytes_total{instance=~\"$instance\", device=\"$netdev\"}[30s])",
              "hide": false,
              "interval": "",
              "legendFormat": "{{device}}_in",
              "refId": "A"
            },
            {
              "expr": "irate(node_network_transmit_bytes_total{instance=~\"$instance\", device=\"$netdev\"}[30s])",
              "hide": false,
              "interval": "",
              "legendFormat": "{{device}}_out",
              "refId": "B"
            },
            {
              "exemplar": true,
              "expr": "irate(node_network_receive_bytes_total{instance=~\"$instance\", device=\"$netdev\"}[30s]) /\nirate(node_network_receive_packets_total{instance=~\"$instance\", device=\"$netdev\"}[30s])",
              "hide": false,
              "interval": "",
              "legendFormat": "{{device}}_in per packets",
              "refId": "C"
            },
            {
              "exemplar": true,
              "expr": "irate(node_network_transmit_bytes_total{instance=~\"$instance\", device=\"$netdev\"}[30s]) /\nirate(node_network_transmit_packets_total{instance=~\"$instance\", device=\"$netdev\"}[30s])",
              "hide": false,
              "interval": "",
              "legendFormat": "{{device}}_out per packets",
              "refId": "D"
            }
          ],
          "thresholds": [],
          "timeFrom": null,
          "timeRegions": [],
          "timeShift": null,
          "title": "Network Traffic",
          "tooltip": {
            "shared": true,
            "sort": 0,
            "value_type": "individual"
          },
          "type": "graph",
          "xaxis": {
            "buckets": null,
            "mode": "time",
            "name": null,
            "show": true,
            "values": []
          },
          "yaxes": [
            {
              "$$hashKey": "object:1216",
              "format": "binBps",
              "label": null,
              "logBase": 1,
              "max": null,
              "min": null,
              "show": true
            },
            {
              "$$hashKey": "object:1217",
              "format": "binBps",
              "label": null,
              "logBase": 1,
              "max": null,
              "min": null,
              "show": true
            }
          ],
          "yaxis": {
            "align": false,
            "alignLevel": null
          }
        },
        {
          "aliasColors": {},
          "bars": false,
          "dashLength": 10,
          "dashes": false,
          "datasource": null,
          "fieldConfig": {
            "defaults": {},
            "overrides": []
          },
          "fill": 1,
          "fillGradient": 0,
          "gridPos": {
            "h": 7,
            "w": 12,
            "x": 12,
            "y": 65
          },
          "hiddenSeries": false,
          "id": 16,
          "legend": {
            "avg": false,
            "current": false,
            "max": false,
            "min": false,
            "show": true,
            "total": false,
            "values": false
          },
          "lines": true,
          "linewidth": 2,
          "nullPointMode": "null",
          "options": {
            "alertThreshold": true
          },
          "percentage": false,
          "pluginVersion": "7.5.5",
          "pointradius": 2,
          "points": false,
          "renderer": "flot",
          "seriesOverrides": [],
          "spaceLength": 10,
          "stack": false,
          "steppedLine": false,
          "targets": [
            {
              "expr": "node_disk_io_now{instance=~\"$instance\", device=\"$device\"}",
              "interval": "",
              "legendFormat": "{{ device }}",
              "refId": "A"
            }
          ],
          "thresholds": [],
          "timeFrom": null,
          "timeRegions": [],
          "timeShift": null,
          "title": "Disk Queue Length",
          "tooltip": {
            "shared": true,
            "sort": 0,
            "value_type": "individual"
          },
          "type": "graph",
          "xaxis": {
            "buckets": null,
            "mode": "time",
            "name": null,
            "show": true,
            "values": []
          },
          "yaxes": [
            {
              "$$hashKey": "object:1027",
              "format": "short",
              "label": null,
              "logBase": 1,
              "max": null,
              "min": null,
              "show": true
            },
            {
              "$$hashKey": "object:1028",
              "format": "short",
              "label": null,
              "logBase": 1,
              "max": null,
              "min": null,
              "show": true
            }
          ],
          "yaxis": {
            "align": false,
            "alignLevel": null
          }
        },
        {
          "aliasColors": {},
          "bars": false,
          "dashLength": 10,
          "dashes": false,
          "datasource": null,
          "fieldConfig": {
            "defaults": {},
            "overrides": []
          },
          "fill": 1,
          "fillGradient": 0,
          "gridPos": {
            "h": 8,
            "w": 12,
            "x": 0,
            "y": 73
          },
          "hiddenSeries": false,
          "id": 19,
          "legend": {
            "avg": false,
            "current": false,
            "max": false,
            "min": false,
            "show": true,
            "total": false,
            "values": false
          },
          "lines": true,
          "linewidth": 2,
          "nullPointMode": "null",
          "options": {
            "alertThreshold": true
          },
          "percentage": false,
          "pluginVersion": "7.5.5",
          "pointradius": 2,
          "points": false,
          "renderer": "flot",
          "seriesOverrides": [],
          "spaceLength": 10,
          "stack": false,
          "steppedLine": false,
          "targets": [
            {
              "expr": "node_netstat_Tcp_CurrEstab{instance=~\"$instance\"}",
              "hide": false,
              "interval": "",
              "legendFormat": "established",
              "refId": "A"
            },
            {
              "expr": "node_netstat_Tcp_ActiveOpens{instance=~\"$instance\"}",
              "interval": "",
              "legendFormat": "active open",
              "refId": "B"
            },
            {
              "expr": "node_netstat_Tcp_RetransSegs{instance=~\"$instance\"}",
              "interval": "",
              "legendFormat": "retrans segs",
              "refId": "C"
            }
          ],
          "thresholds": [],
          "timeFrom": null,
          "timeRegions": [],
          "timeShift": null,
          "title": "NetStat",
          "tooltip": {
            "shared": true,
            "sort": 0,
            "value_type": "individual"
          },
          "type": "graph",
          "xaxis": {
            "buckets": null,
            "mode": "time",
            "name": null,
            "show": true,
            "values": []
          },
          "yaxes": [
            {
              "$$hashKey": "object:1216",
              "format": "short",
              "label": null,
              "logBase": 1,
              "max": null,
              "min": null,
              "show": true
            },
            {
              "$$hashKey": "object:1217",
              "format": "short",
              "label": null,
              "logBase": 1,
              "max": null,
              "min": null,
              "show": true
            }
          ],
          "yaxis": {
            "align": false,
            "alignLevel": null
          }
        }
      ],
      "title": "Network",
      "type": "row"
    }
  ],
  "refresh": "10s",
  "schemaVersion": 27,
  "style": "dark",
  "tags": [],
  "templating": {
    "list": [
      {
        "allValue": null,
        "current": {
          "selected": false,
          "text": "cmgo-6texc5f3",
          "value": "cmgo-6texc5f3"
        },
        "datasource": "prom-109",
        "definition": "label_values(node_cpu_seconds_total, job)",
        "description": null,
        "error": {
          "config": {
            "headers": {
              "X-Grafana-Org-Id": 1
            },
            "hideFromInspector": true,
            "method": "GET",
            "retry": 0,
            "url": "api/datasources/proxy/1/api/v1/series?match%5B%5D=node_cpu_seconds_total&start=1625638892&end=1625639792"
          },
          "data": {
            "error": "Bad Gateway",
            "message": "<h1>无法访问此网站</h1>9.185.145.109:8081 拒绝了你的连接请求。<br><br>请试试以下办法：<ul><li>确认目标服务器是否宕机：<br><b>telnet 9.185.145.109 8081</b></li></ul><br><br><small>如果你的问题仍然无法解决，可以企业微信联系 <b>智能网关助手</b> 或 <b>8000助手</b> 协助处理。</small>",
            "response": "<h1>无法访问此网站</h1>9.185.145.109:8081 拒绝了你的连接请求。<br><br>请试试以下办法：<ul><li>确认目标服务器是否宕机：<br><b>telnet 9.185.145.109 8081</b></li></ul><br><br><small>如果你的问题仍然无法解决，可以企业微信联系 <b>智能网关助手</b> 或 <b>8000助手</b> 协助处理。</small>"
          },
          "message": "<h1>无法访问此网站</h1>9.185.145.109:8081 拒绝了你的连接请求。<br><br>请试试以下办法：<ul><li>确认目标服务器是否宕机：<br><b>telnet 9.185.145.109 8081</b></li></ul><br><br><small>如果你的问题仍然无法解决，可以企业微信联系 <b>智能网关助手</b> 或 <b>8000助手</b> 协助处理。</small>",
          "status": 502,
          "statusText": "Bad Gateway"
        },
        "hide": 0,
        "includeAll": false,
        "label": "Job",
        "multi": false,
        "name": "job",
        "options": [],
        "query": {
          "query": "label_values(node_cpu_seconds_total, job)",
          "refId": "prom-109-job-Variable-Query"
        },
        "refresh": 2,
        "regex": "",
        "skipUrlSync": false,
        "sort": 0,
        "tagValuesQuery": "",
        "tags": [],
        "tagsQuery": "",
        "type": "query",
        "useTags": false
      },
      {
        "allValue": null,
        "current": {
          "selected": false,
          "text": "9.55.215.183:9100",
          "value": "9.55.215.183:9100"
        },
        "datasource": "prom-109",
        "definition": "label_values(node_cpu_seconds_total{job=\"$job\"}, instance)",
        "description": null,
        "error": {
          "config": {
            "headers": {
              "X-Grafana-Org-Id": 1
            },
            "hideFromInspector": true,
            "method": "GET",
            "retry": 0,
            "url": "api/datasources/proxy/1/api/v1/series?match%5B%5D=node_cpu_seconds_total%7Bjob%3D%22cmgo-6texc5f3%22%7D&start=1625638892&end=1625639792"
          },
          "data": {
            "error": "Bad Gateway",
            "message": "<h1>无法访问此网站</h1>9.185.145.109:8081 拒绝了你的连接请求。<br><br>请试试以下办法：<ul><li>确认目标服务器是否宕机：<br><b>telnet 9.185.145.109 8081</b></li></ul><br><br><small>如果你的问题仍然无法解决，可以企业微信联系 <b>智能网关助手</b> 或 <b>8000助手</b> 协助处理。</small>",
            "response": "<h1>无法访问此网站</h1>9.185.145.109:8081 拒绝了你的连接请求。<br><br>请试试以下办法：<ul><li>确认目标服务器是否宕机：<br><b>telnet 9.185.145.109 8081</b></li></ul><br><br><small>如果你的问题仍然无法解决，可以企业微信联系 <b>智能网关助手</b> 或 <b>8000助手</b> 协助处理。</small>"
          },
          "message": "<h1>无法访问此网站</h1>9.185.145.109:8081 拒绝了你的连接请求。<br><br>请试试以下办法：<ul><li>确认目标服务器是否宕机：<br><b>telnet 9.185.145.109 8081</b></li></ul><br><br><small>如果你的问题仍然无法解决，可以企业微信联系 <b>智能网关助手</b> 或 <b>8000助手</b> 协助处理。</small>",
          "status": 502,
          "statusText": "Bad Gateway"
        },
        "hide": 0,
        "includeAll": true,
        "label": "Host",
        "multi": false,
        "name": "instance",
        "options": [],
        "query": {
          "query": "label_values(node_cpu_seconds_total{job=\"$job\"}, instance)",
          "refId": "prom-109-instance-Variable-Query"
        },
        "refresh": 2,
        "regex": "",
        "skipUrlSync": false,
        "sort": 0,
        "tagValuesQuery": "",
        "tags": [],
        "tagsQuery": "",
        "type": "query",
        "useTags": false
      },
      {
        "allValue": null,
        "current": {
          "selected": false,
          "text": "md0",
          "value": "md0"
        },
        "datasource": "prom-109",
        "definition": "label_values(node_filesystem_avail_bytes{instance=~\"$instance\"}, device)",
        "description": null,
        "error": {
          "config": {
            "headers": {
              "X-Grafana-Org-Id": 1
            },
            "hideFromInspector": true,
            "method": "GET",
            "retry": 0,
            "url": "api/datasources/proxy/1/api/v1/series?match%5B%5D=node_filesystem_avail_bytes%7Binstance%3D~%229%5C%5C.55%5C%5C.215%5C%5C.183%3A9100%22%7D&start=1625638892&end=1625639792"
          },
          "data": {
            "error": "Bad Gateway",
            "message": "<h1>无法访问此网站</h1>9.185.145.109:8081 拒绝了你的连接请求。<br><br>请试试以下办法：<ul><li>确认目标服务器是否宕机：<br><b>telnet 9.185.145.109 8081</b></li></ul><br><br><small>如果你的问题仍然无法解决，可以企业微信联系 <b>智能网关助手</b> 或 <b>8000助手</b> 协助处理。</small>",
            "response": "<h1>无法访问此网站</h1>9.185.145.109:8081 拒绝了你的连接请求。<br><br>请试试以下办法：<ul><li>确认目标服务器是否宕机：<br><b>telnet 9.185.145.109 8081</b></li></ul><br><br><small>如果你的问题仍然无法解决，可以企业微信联系 <b>智能网关助手</b> 或 <b>8000助手</b> 协助处理。</small>"
          },
          "message": "<h1>无法访问此网站</h1>9.185.145.109:8081 拒绝了你的连接请求。<br><br>请试试以下办法：<ul><li>确认目标服务器是否宕机：<br><b>telnet 9.185.145.109 8081</b></li></ul><br><br><small>如果你的问题仍然无法解决，可以企业微信联系 <b>智能网关助手</b> 或 <b>8000助手</b> 协助处理。</small>",
          "status": 502,
          "statusText": "Bad Gateway"
        },
        "hide": 0,
        "includeAll": false,
        "label": "Disk",
        "multi": false,
        "name": "device",
        "options": [],
        "query": {
          "query": "label_values(node_filesystem_avail_bytes{instance=~\"$instance\"}, device)",
          "refId": "prom-109-device-Variable-Query"
        },
        "refresh": 2,
        "regex": "/(md.*)/",
        "skipUrlSync": false,
        "sort": 0,
        "tagValuesQuery": "",
        "tags": [],
        "tagsQuery": "",
        "type": "query",
        "useTags": false
      },
      {
        "allValue": null,
        "current": {
          "selected": false,
          "text": "bond1",
          "value": "bond1"
        },
        "datasource": "prom-109",
        "definition": "label_values(node_network_receive_bytes_total{instance=~\"$instance\"}, device)",
        "description": null,
        "error": {
          "config": {
            "headers": {
              "X-Grafana-Org-Id": 1
            },
            "hideFromInspector": true,
            "method": "GET",
            "retry": 0,
            "url": "api/datasources/proxy/1/api/v1/series?match%5B%5D=node_network_receive_bytes_total%7Binstance%3D~%229%5C%5C.55%5C%5C.215%5C%5C.183%3A9100%22%7D&start=1625638892&end=1625639792"
          },
          "data": {
            "error": "Bad Gateway",
            "message": "<h1>无法访问此网站</h1>9.185.145.109:8081 拒绝了你的连接请求。<br><br>请试试以下办法：<ul><li>确认目标服务器是否宕机：<br><b>telnet 9.185.145.109 8081</b></li></ul><br><br><small>如果你的问题仍然无法解决，可以企业微信联系 <b>智能网关助手</b> 或 <b>8000助手</b> 协助处理。</small>",
            "response": "<h1>无法访问此网站</h1>9.185.145.109:8081 拒绝了你的连接请求。<br><br>请试试以下办法：<ul><li>确认目标服务器是否宕机：<br><b>telnet 9.185.145.109 8081</b></li></ul><br><br><small>如果你的问题仍然无法解决，可以企业微信联系 <b>智能网关助手</b> 或 <b>8000助手</b> 协助处理。</small>"
          },
          "message": "<h1>无法访问此网站</h1>9.185.145.109:8081 拒绝了你的连接请求。<br><br>请试试以下办法：<ul><li>确认目标服务器是否宕机：<br><b>telnet 9.185.145.109 8081</b></li></ul><br><br><small>如果你的问题仍然无法解决，可以企业微信联系 <b>智能网关助手</b> 或 <b>8000助手</b> 协助处理。</small>",
          "status": 502,
          "statusText": "Bad Gateway"
        },
        "hide": 0,
        "includeAll": false,
        "label": "NetDev",
        "multi": false,
        "name": "netdev",
        "options": [],
        "query": {
          "query": "label_values(node_network_receive_bytes_total{instance=~\"$instance\"}, device)",
          "refId": "prom-109-netdev-Variable-Query"
        },
        "refresh": 2,
        "regex": "",
        "skipUrlSync": false,
        "sort": 0,
        "tagValuesQuery": "",
        "tags": [],
        "tagsQuery": "",
        "type": "query",
        "useTags": false
      },
      {
        "allValue": null,
        "current": {
          "selected": false,
          "text": "All",
          "value": "$__all"
        },
        "datasource": "prom-109",
        "definition": "label_values(node_cpu_seconds_total{instance=~\"$instance\"}, cpu)",
        "description": null,
        "error": {
          "config": {
            "headers": {
              "X-Grafana-Org-Id": 1
            },
            "hideFromInspector": true,
            "method": "GET",
            "retry": 0,
            "url": "api/datasources/proxy/1/api/v1/series?match%5B%5D=node_cpu_seconds_total%7Binstance%3D~%229%5C%5C.55%5C%5C.215%5C%5C.183%3A9100%22%7D&start=1625638892&end=1625639792"
          },
          "data": {
            "error": "Bad Gateway",
            "message": "<h1>无法访问此网站</h1>9.185.145.109:8081 拒绝了你的连接请求。<br><br>请试试以下办法：<ul><li>确认目标服务器是否宕机：<br><b>telnet 9.185.145.109 8081</b></li></ul><br><br><small>如果你的问题仍然无法解决，可以企业微信联系 <b>智能网关助手</b> 或 <b>8000助手</b> 协助处理。</small>",
            "response": "<h1>无法访问此网站</h1>9.185.145.109:8081 拒绝了你的连接请求。<br><br>请试试以下办法：<ul><li>确认目标服务器是否宕机：<br><b>telnet 9.185.145.109 8081</b></li></ul><br><br><small>如果你的问题仍然无法解决，可以企业微信联系 <b>智能网关助手</b> 或 <b>8000助手</b> 协助处理。</small>"
          },
          "message": "<h1>无法访问此网站</h1>9.185.145.109:8081 拒绝了你的连接请求。<br><br>请试试以下办法：<ul><li>确认目标服务器是否宕机：<br><b>telnet 9.185.145.109 8081</b></li></ul><br><br><small>如果你的问题仍然无法解决，可以企业微信联系 <b>智能网关助手</b> 或 <b>8000助手</b> 协助处理。</small>",
          "status": 502,
          "statusText": "Bad Gateway"
        },
        "hide": 0,
        "includeAll": true,
        "label": "Core",
        "multi": false,
        "name": "core",
        "options": [],
        "query": {
          "query": "label_values(node_cpu_seconds_total{instance=~\"$instance\"}, cpu)",
          "refId": "StandardVariableQuery"
        },
        "refresh": 2,
        "regex": "",
        "skipUrlSync": false,
        "sort": 1,
        "tagValuesQuery": "",
        "tags": [],
        "tagsQuery": "",
        "type": "query",
        "useTags": false
      }
    ]
  },
  "time": {
    "from": "now-15m",
    "to": "now"
  },
  "timepicker": {},
  "timezone": "",
  "title": "Host",
  "uid": "GMtqwtCMk",
  "version": 29
}
```