# 🏭 SmartFactory Intelligence Platform

## Overview
An advanced Industrial IoT data pipeline with predictive maintenance capabilities that processes data from industrial sensors, SCADA systems, MES, and ERP to provide predictive maintenance, quality control, energy optimization, and OEE (Overall Equipment Effectiveness) tracking.

## Architecture
```
Industrial Sensors ──┐
SCADA Systems ───────┼─→ MQTT ─→ Airflow ─→ InfluxDB ─→ Grafana
MES Systems ─────────┤              ├─→ TensorFlow ──→ ML Models
ERP Systems ─────────┘              └─→ Modbus ─────→ Real-time Control
```

## Features
- **Predictive Maintenance**: AI-powered equipment failure prediction
- **Quality Control**: Real-time quality monitoring and defect detection
- **Energy Optimization**: Smart energy management and cost reduction
- **OEE Tracking**: Overall Equipment Effectiveness monitoring
- **Production Planning**: Optimized scheduling and resource allocation
- **Safety Monitoring**: Real-time safety alerts and compliance tracking
- **Digital Twin**: Virtual factory representation for simulation

## Tech Stack
- **Orchestration**: Apache Airflow 2.8+
- **Time-Series DB**: InfluxDB 2.0
- **Message Broker**: MQTT (Eclipse Mosquitto)
- **ML/AI**: TensorFlow, scikit-learn, Prophet
- **Visualization**: Grafana, Streamlit
- **Industrial Protocols**: Modbus, OPC-UA, Ethernet/IP
- **Edge Computing**: Docker containers on industrial PCs

## Project Structure
```
09-smartfactory-intelligence-platform/
├── dags/
│   ├── sensor_data_ingestion.py
│   ├── predictive_maintenance.py
│   ├── quality_control.py
│   └── energy_optimization.py
├── edge/
│   ├── mqtt_collectors/
│   ├── modbus_clients/
│   └── opc_ua_clients/
├── docker/
│   ├── docker-compose.yml
│   ├── influxdb/
│   ├── grafana/
│   └── mqtt/
├── scripts/
│   ├── data_collectors/
│   ├── ml_models/
│   ├── predictive_analytics/
│   └── utils/
├── dashboards/
│   ├── grafana/
│   └── streamlit/
├── config/
└── requirements.txt
```

## Quick Start

### Prerequisites
- Docker and Docker Compose
- Industrial network access
- MQTT broker setup
- InfluxDB instance

### Setup Instructions

1. **Clone and navigate to project directory**
   ```bash
   cd 09-smartfactory-intelligence-platform
   ```

2. **Set up environment variables**
   ```bash
   cp .env.template .env
   # Edit .env file with your industrial system credentials
   ```

3. **Required Configurations**
   - **MQTT Broker**: Industrial MQTT broker settings
   - **Modbus Devices**: PLC and device configurations
   - **OPC-UA Servers**: Industrial automation server settings
   - **InfluxDB**: Time-series database credentials
   - **SCADA Integration**: SCADA system API access

4. **Start the services**
   ```bash
   docker-compose up -d
   ```

5. **Initialize databases and deploy edge collectors**
   ```bash
   # Initialize InfluxDB
   docker-compose exec influxdb influx setup \
     --username admin \
     --password admin123 \
     --org smartfactory \
     --bucket sensors
   
   # Deploy edge collectors
   docker-compose up -d mqtt-collector modbus-collector
   ```

6. **Access the dashboards**
   - **Airflow UI**: http://localhost:8080
   - **Grafana**: http://localhost:3000 (admin/admin123)
   - **InfluxDB UI**: http://localhost:8086
   - **Streamlit Dashboard**: http://localhost:8501

## Data Sources

### Industrial Sensors
- **Temperature Sensors**: Equipment and ambient temperature monitoring
- **Vibration Sensors**: Machine health and bearing condition monitoring
- **Pressure Sensors**: Hydraulic and pneumatic system monitoring
- **Flow Sensors**: Fluid and gas flow measurement
- **Current Sensors**: Motor and electrical system monitoring

### Industrial Systems
- **SCADA**: Supervisory control and data acquisition systems
- **MES**: Manufacturing execution systems
- **ERP**: Enterprise resource planning systems
- **PLC**: Programmable logic controllers
- **HMI**: Human-machine interfaces

### External Data
- **Weather Data**: Environmental conditions affecting production
- **Energy Prices**: Real-time electricity pricing
- **Supply Chain**: Raw material availability and pricing
- **Maintenance Records**: Historical maintenance data

## Key Features

### Predictive Maintenance
- **Failure Prediction**: AI models predicting equipment failures
- **Maintenance Scheduling**: Optimized maintenance planning
- **Spare Parts Management**: Predictive inventory management
- **Cost Optimization**: Minimize maintenance costs and downtime
- **Root Cause Analysis**: Automated failure analysis

### Quality Control
- **Real-time Monitoring**: Continuous quality parameter tracking
- **Defect Detection**: AI-powered defect identification
- **Statistical Process Control**: SPC charts and control limits
- **Quality Prediction**: Predict quality issues before they occur
- **Compliance Tracking**: Regulatory compliance monitoring

### Energy Optimization
- **Energy Monitoring**: Real-time energy consumption tracking
- **Peak Demand Management**: Avoid peak demand charges
- **Energy Efficiency**: Identify energy waste and optimization opportunities
- **Carbon Footprint**: Track and reduce environmental impact
- **Cost Analysis**: Energy cost allocation and optimization

## ML Models & Analytics

### Predictive Maintenance Models
- **Anomaly Detection**: Isolation Forest for equipment anomalies
- **Failure Prediction**: LSTM networks for time-series prediction
- **Remaining Useful Life**: RUL estimation models
- **Condition Monitoring**: Health score calculation
- **Maintenance Optimization**: Genetic algorithms for scheduling

### Quality Control Models
- **Defect Classification**: CNN models for visual inspection
- **Process Optimization**: Reinforcement learning for parameter tuning
- **Quality Prediction**: Regression models for quality metrics
- **Control Chart Analysis**: Statistical process control automation
- **Six Sigma Analytics**: DMAIC methodology implementation

### Energy Optimization Models
- **Load Forecasting**: Prophet for energy demand prediction
- **Optimization Algorithms**: Linear programming for energy scheduling
- **Efficiency Models**: Energy efficiency scoring and benchmarking
- **Peak Shaving**: Smart load management algorithms
- **Renewable Integration**: Solar and wind energy optimization

## Real-time Processing

### Edge Computing
- **Local Processing**: Edge devices for real-time analysis
- **Data Filtering**: Reduce data transmission to cloud
- **Local Alerts**: Immediate response to critical conditions
- **Offline Capability**: Continue operation during network outages
- **Security**: Local data processing for sensitive information

### Stream Processing
- **MQTT Streaming**: Real-time sensor data ingestion
- **Complex Event Processing**: Multi-sensor event correlation
- **Real-time Analytics**: Immediate insights and alerts
- **Data Fusion**: Combine multiple data sources
- **Edge-to-Cloud**: Seamless data flow from edge to cloud

## Industrial Protocols

### Communication Protocols
- **Modbus TCP/RTU**: PLC and device communication
- **OPC-UA**: Industrial automation standard
- **Ethernet/IP**: Allen-Bradley and Rockwell systems
- **PROFINET**: Siemens industrial networking
- **BACnet**: Building automation systems

### Data Integration
- **Protocol Conversion**: Convert between different protocols
- **Data Normalization**: Standardize data formats
- **Time Synchronization**: Ensure accurate timestamps
- **Data Validation**: Verify data integrity and quality
- **Error Handling**: Robust error recovery mechanisms

## Use Cases

### Manufacturing Operations
- **Production Optimization**: Maximize throughput and efficiency
- **Downtime Reduction**: Minimize unplanned equipment downtime
- **Quality Improvement**: Reduce defects and rework
- **Energy Management**: Optimize energy consumption and costs
- **Safety Enhancement**: Improve workplace safety and compliance

### Maintenance Management
- **Condition-Based Maintenance**: Maintain based on actual condition
- **Predictive Maintenance**: Prevent failures before they occur
- **Maintenance Planning**: Optimize maintenance schedules
- **Spare Parts Optimization**: Reduce inventory costs
- **Technician Efficiency**: Improve maintenance productivity

### Business Intelligence
- **OEE Tracking**: Monitor overall equipment effectiveness
- **KPI Dashboards**: Real-time performance indicators
- **Cost Analysis**: Track and optimize operational costs
- **Benchmarking**: Compare performance across facilities
- **Reporting**: Automated reports for management

## Dashboards & Monitoring

### Operations Dashboard
- **Real-time Metrics**: Live production and equipment status
- **OEE Tracking**: Availability, performance, and quality metrics
- **Alarm Management**: Active alarms and notifications
- **Production Planning**: Current and planned production schedules
- **Energy Monitoring**: Real-time energy consumption

### Maintenance Dashboard
- **Equipment Health**: Health scores and condition indicators
- **Maintenance Schedule**: Upcoming and overdue maintenance
- **Failure Predictions**: Predicted failures and recommendations
- **Work Orders**: Active and completed maintenance work
- **Spare Parts**: Inventory levels and requirements

### Quality Dashboard
- **Quality Metrics**: Real-time quality indicators
- **Control Charts**: Statistical process control charts
- **Defect Tracking**: Defect rates and root causes
- **Compliance Status**: Regulatory compliance indicators
- **Quality Trends**: Historical quality performance

## Safety & Compliance

### Safety Monitoring
- **Safety Interlocks**: Monitor safety system status
- **Gas Detection**: Hazardous gas monitoring
- **Emergency Stops**: Track emergency stop activations
- **Personal Safety**: Worker safety monitoring
- **Incident Tracking**: Safety incident recording and analysis

### Regulatory Compliance
- **Environmental Monitoring**: Emissions and waste tracking
- **Quality Standards**: ISO 9001, Six Sigma compliance
- **Safety Regulations**: OSHA, local safety requirements
- **Energy Standards**: ISO 50001 energy management
- **Data Security**: Industrial cybersecurity standards

## Performance Metrics

### Operational KPIs
- **OEE**: Overall Equipment Effectiveness
- **MTBF**: Mean Time Between Failures
- **MTTR**: Mean Time To Repair
- **First Pass Yield**: Quality metric
- **Energy Efficiency**: Energy per unit produced

### Financial KPIs
- **Maintenance Costs**: Total maintenance expenditure
- **Energy Costs**: Total energy expenditure
- **Production Costs**: Cost per unit produced
- **Downtime Costs**: Cost of unplanned downtime
- **ROI**: Return on investment for improvements

## Advanced Features

### Digital Twin
- **Virtual Factory**: Digital representation of physical factory
- **Simulation**: Test scenarios without affecting production
- **Optimization**: Optimize processes in virtual environment
- **Training**: Train operators using digital twin
- **Predictive Modeling**: Model future scenarios

### AI/ML Integration
- **AutoML**: Automated machine learning for process optimization
- **Computer Vision**: Visual inspection and quality control
- **Natural Language Processing**: Analyze maintenance logs
- **Reinforcement Learning**: Optimize control parameters
- **Federated Learning**: Collaborative learning across facilities

## ROI & Business Impact

### Expected Outcomes
- **15-25% reduction** in unplanned downtime
- **10-20% improvement** in OEE
- **20-30% reduction** in maintenance costs
- **5-15% reduction** in energy consumption
- **10-25% improvement** in product quality

### Success Metrics
- Predictive maintenance accuracy > 85%
- Energy cost reduction of $100K+ annually
- Quality defect reduction by 50%
- Maintenance cost savings of $200K+ annually
- Safety incident reduction by 75%