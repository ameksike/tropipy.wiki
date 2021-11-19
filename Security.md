
```python
TppSdk = TropiPy.sdk({
   "credential": {
		'id': 'cf33a19425421dcdfc82d26af3b126d0',
		'secret': '4a7eb4562e21eca14b9318d685950e3e',
		'scope': 'ALLOW_GET_PROFILE_DATA ALLOW_GET_BALANCE ALLOW_EXTERNAL_CHARGE'
	}
})
```

```python
result = TppSdk.get("Security").login()
```

```json
{
   "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJjcmVkZW5WEzMGzNDh9.1052cZFEHQk", 
   "refresh_token": "QWxhbWVzYSA6OGVkODlmMDQ1MzM0ZTQ2ZGExYzZjMWM4NDRmZjYyM2Q6dW5kZWZpbmVk", 
   "token_type": "Bearer", 
   "expires_in": 1637285348, 
   "scope": "ALLOW_EXTERNAL_CHARGE ALLOW_CREATE_BENEFICIARY ALLOW_UPDATE_BENEFICIARY ALLOW_PAYMENT_IN ALLOW_PAYMENT_OUT  ALLOW_MARKET_PURCHASES ALLOW_GET_PROFILE_DATA ALLOW_GET_BALANCE ALLOW_GET_MOVEMENT_LIST"
}
```