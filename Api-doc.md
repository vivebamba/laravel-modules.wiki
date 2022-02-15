# Bamba Partners API

## Partner Admins set password

`GET <api_domain>/api/partner/<partner_admin_uuid>/channel/<channel_code>/link-for-password`

Response - 200

```jsx
{
	"message": null,
	"data": {
		"link": "https:\/\/vivebamba.com\/partners\/<generated_token>"
	},
	"errors": null,
	"code": 0
}
```

`POST <api_domain>/api/partner/login-info`

Request

```jsx
{
	"password_token": "<generated_token>"
}
```

Response - 200

```jsx
{
	"message": null,
	"data": {
		"company": "BAMBA",
		"logo": null,
		"name": "Demo",
		"last_name": "Partner"
	},
	"errors": null,
	"code": 0
}
```

`POST <api_domain>/api/partner/set-password`

Request

```jsx
{
	"password_token": "<generated_token>",
	"password": "SuperDuperPassword"
}
```

Response - 200

```jsx
{
	"message": "El password fue establecido con éxito.",
	"data": null,
	"errors": null,
	"code": 0
}
```