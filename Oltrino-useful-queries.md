This is a list of useful queries for getting data related to OltrEconomia Festival 2019

Setup
```ruby
oef = Group.find ID
oltrino = Currency.find ID
# To avoid database logs
old_logger = ActiveRecord::Base.logger
ActiveRecord::Base.logger = nil
```

Total # of Sellers (used also for other roles)
```ruby
Membership.where(group: oef, role: 'editor').count
```

\# of ◎ Wallets with at least 1 transaction (including sellers’ and issuer’s wallets)
```ruby
Wallet.where(currency: oltrino).select{|wallet| wallet.transactions.count > 0}.count
```

Total # of ◎ transactions
```ruby
Transaction.select {|t| t.to_wallet.currency == oltrino}.count
```

Number of ◎ transacions before June 3rd 2019 at 2:00 am.
```ruby
Transaction.where('created_at < ?', DateTime.new(2019, 6, 3, 2, 0, 0).in_time_zone).select {|t| t.to_wallet.currency == oltrino}.count
```

Total ◎ amount exchanged
```ruby
Transaction.select {|t| t.to_wallet.currency == oltrino}.map(&:amount).reduce(&:+).to_f
```