# 22nd Century Sporting League - Transportation Optimization Analysis

## Project Overview

This project analyzes transportation logistics for The 22nd Century Sporting League's 2102 season. The analysis focuses on two critical cost optimization areas:

1. **Fleet Size Optimization**: Determining the minimum number of jets needed to handle all team travel
2. **Fuel Cost Projection**: Forecasting 2102 fuel expenses based on 2101 pricing trends

## Business Context

After the inaugural 2101 season, The League identified transportation logistics as a major variable in scheduling and cost management. This analysis provides data-driven insights to:

- Minimize capital expenditure on jet fleet ownership
- Project operational costs for fuel consumption
- Optimize game scheduling around transportation constraints

## Data Sources

### `team_flights.csv`
Contains the complete 2102 season flight schedule with the following columns:

| Column | Description |
|--------|-------------|
| `team_name` | Official team name |
| `departure_datetime` | Date and Time (UTC) when the flight departs |
| `landing_datetime` | Date and Time (UTC) when the flight lands |
| `travel_distance_miles` | Distance of the flight in miles |

### `fuel_prices_2101.csv`
Historical fuel pricing data from the 2101 season:

| Column | Description |
|--------|-------------|
| `date` | Date when fuel price was recorded (index) |
| `fuel_price` | Fuel price in dollars per gallon |

## Key Assumptions

The analysis is based on the following operational parameters:

- **Average Flight Speed**: 500 MPH
- **Fuel Consumption**: 1 gallon per mile traveled
- **Fueling Schedule**: Jets fuel up on departure date at that day's fuel price
- **Fleet Usage**: Each jet can only serve one team at a time

## Analysis Approach

### Maximum Jets Required

**Method**: Time-series event analysis

1. Create a timeline of all departure and landing events
2. Track cumulative teams in flight at each event
3. Identify peak simultaneous flights
4. Visualize flight concurrency throughout the season

**Output**: `max_teams_in_flight` - The minimum number of jets The League must own

### Total Fuel Spend Projection

**Method**: SARIMA time-series forecasting

1. **Model Selection**: SARIMA(1,1,1)(1,1,1,7)
   - Accounts for weekly seasonality in fuel prices
   - Captures trend and autoregressive patterns
   
2. **Forecasting Process**:
   - Train model on complete 2101 fuel price history
   - Project prices through end of 2102 season
   - Match each flight departure date with forecasted price
   
3. **Cost Calculation**:
   - For each flight: `fuel_cost = travel_distance_miles × fuel_price_on_departure_date`
   - Sum all flight costs for total spend

**Output**: `total_fuel_spend_2102_dollars` - Total projected fuel expenditure


### Model Justification

**Why SARIMA?**
- Fuel prices exhibit seasonal patterns (weekly cycles)
- Non-stationary data requires differencing
- Autoregressive component captures price momentum
- Seasonal component handles recurring patterns

**Model Parameters**:
- `order=(1,1,1)`: AR(1), I(1), MA(1) for trend
- `seasonal_order=(1,1,1,7)`: Weekly seasonality
- `enforce_stationarity=False`: Allows more flexible fitting
- `enforce_invertibility=False`: Prevents convergence issues