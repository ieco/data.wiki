# ESIOS API errors

## Hora repetida entre el 26-27 de octubre

`{'datetime': '2019-10-27T02:00:00.000+02:00',`
  `'datetime_utc': '**2019-10-27T00:00:00Z**',`
  `'geo_ids': [3],`
  `'tz_time': '2019-10-27T00:00:00.000Z',`
  `'value': 59.38},`
 `{'datetime': '2019-10-27T02:00:00.000+01:00',`
  `'datetime_utc': '**2019-10-27T00:00:00Z**',`
  `'geo_ids': [3],`
  `'tz_time': '2019-10-27T01:00:00.000Z',`
  `'value': 59.31}`

To find it

`indicator_filtered[indicator_filtered.index != required_index]`

`2019-10-27 00:00:00+00:00    59.31`
`dtype: float64`

