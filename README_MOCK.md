# Mock Server Support

This branch adds support for using a mock BlueLink API server for testing and development without hitting real API endpoints or rate limits.

## Environment Variable

Set the `BLUELINK_MOCK_BASE_URL` environment variable to point to your mock server:

```bash
export BLUELINK_MOCK_BASE_URL=http://localhost:8001
```

## Usage

### With Django

```python
# In your Django settings or .env file
BLUELINK_MOCK_BASE_URL=http://localhost:8001

# Or set it programmatically before importing the library
import os
os.environ['BLUELINK_MOCK_BASE_URL'] = 'http://localhost:8001'

# Then use the library normally
from hyundai_kia_connect_api import VehicleManager

vm = VehicleManager(
    region=1,  # Europe
    brand=1,   # Kia
    username="your_username",
    password="your_password",
    pin="1234"
)
```

### Running Tests

```bash
# Start the mock server first
cd bluelink_mock_server
./run.sh

# In another terminal, set the environment variable and run your tests
export BLUELINK_MOCK_BASE_URL=http://localhost:8001
python manage.py test
```

## How It Works

When `BLUELINK_MOCK_BASE_URL` is set:
- All API calls are redirected to the mock server
- The library behaves identically to production
- No real vehicles are affected
- No rate limiting from the real API

When `BLUELINK_MOCK_BASE_URL` is **not** set:
- Library uses the real BlueLink API endpoints (production behavior)

## Mock Server

The mock server is located in the main Django project at `bluelink_mock_server/`.

See `bluelink_mock_server/README.md` for:
- Setup instructions
- API endpoint documentation
- Testing examples
- Configuration options

## Installation

Update your `requirements.txt` to use this branch:

```
git+https://github.com/mehditerraneen/hyundai_kia_connect_api.git@mock-server-support
```

## Switching Branches

### Production (real API):
```
git+https://github.com/mehditerraneen/hyundai_kia_connect_api.git@master
```

### Development/Testing (mock server support):
```
git+https://github.com/mehditerraneen/hyundai_kia_connect_api.git@mock-server-support
```

## Example: Development Workflow

```bash
# 1. Start mock server
cd bluelink_mock_server
./setup.sh  # First time only
./run.sh

# 2. In another terminal, develop and test
export BLUELINK_MOCK_BASE_URL=http://localhost:8001
python manage.py shell

>>> from hyundai_kia_connect_api import VehicleManager
>>> vm = VehicleManager(region=1, brand=1, username="test", password="test", pin="1234")
>>> # All API calls now go to localhost:8001 instead of real API
```

## Environment Variables Summary

| Variable | Purpose | Example |
|----------|---------|---------|
| `BLUELINK_MOCK_BASE_URL` | Override API base URL | `http://localhost:8001` |

## Logging

When the mock server is active, you'll see log messages:

```
INFO:hyundai_kia_connect_api.KiaUvoApiEU:Using mock server: http://localhost:8001
```

## Limitations

- Authentication endpoints are still mocked (no real login validation)
- Mock server stores data in-memory (resets on restart)
- Limited to lock/unlock operations currently (can be extended)

## Future Enhancements

- Add support for other vehicle operations (climate, charging, etc.)
- Persistent storage for mock data
- More realistic error simulation
- Support for multiple vehicle types
