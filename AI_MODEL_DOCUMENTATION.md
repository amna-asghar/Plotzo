# AI Model Documentation

Service path: `c:\Downloads\Plotzo-Web-Project\Plotzo-Web-Project\ai-service`

## Model
- Algorithm: `HistGradientBoostingRegressor`
- Training dataset: `sklearn.fetch_california_housing`
- Artifact: `ai-service/artifacts/model.joblib`
- Metrics file: `ai-service/artifacts/metrics.json`

## Latest Metrics
- MAE: `0.30419135555068`
- RMSE: `0.45822062108701883`
- R²: `0.8397705288380785`

## Notes
- The service maps listing features (bedrooms, bathrooms, size, geo, property type, city) into model input features.
- `PRICE_SCALE` environment variable is used for market calibration in the final output.
- API fallback behavior:
  - if downstream model is unavailable, backend returns `502` with safe error message
  - no internal stack traces are exposed in API responses

