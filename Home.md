Welcome to the temp wiki!

`"DynamicConfig": {
    "Active" : true,
    "RefreshInterval" : 300,
    "ConfigKey" : "florest_config",
    "CacheKey" : “redis”
}
……..
func refreshConfigAtEveryInterval() {
data := cacheImpl.Get(configKey)
// marshal back to application config
MergeWithOverwrite(data, config)
}
`