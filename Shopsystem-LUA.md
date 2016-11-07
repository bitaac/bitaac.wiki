```xml
<globalevent name="bitaac" interval="2000" script="bitaac.lua" />
```

```lua
function onThink(interval)
    local players = Game.getPlayers()
    if #players == 0 then -- 0 players online, no need to execute the script
        return true
    end

    for _, player in ipairs(players) do
        local query = db.storeQuery('SELECT `id`, `account_id`, `player_id`, `item_id`, `item_count`, `claimed` FROM `__bitaac_store_orders` WHERE `player_id` = '.. player:getGuid() ..' AND `claimed` = 0 LIMIT 1;')
        if query then
            local id = result.getNumber(query, 'id')
            local accountId = result.getNumber(query, 'account_id')
            local playerId = result.getNumber(query, 'player_id')
            local itemId = result.getNumber(query, 'item_id')
            local itemCount = result.getNumber(query, 'item_count')
            local claimed = result.getNumber(query, 'claimed')
            result.free(query)

            if claimed ~= 1 then
                player:getInbox():addItem(itemId, itemCount or 1, false, 1)
                player:sendTextMessage(MESSAGE_INFO_DESCR, ("Congratulations! You have received %dx %s!"):format(itemCount, ItemType(itemId):getName()))
                db.query("UPDATE `__bitaac_store_orders` SET `claimed` = '1' WHERE `player_id` = " .. player:getGuid() .. " AND `id` = ".. id)
            end
        end
    end

    return true
end
```