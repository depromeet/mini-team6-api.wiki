## DataBase Stack

* DB : sqlite3

* User / Social-auth / JWT(Facebook)
* Party
    -  owner(ForeignKey) ,title(Char), timestamp(datetime), Party_participate(ManyToMany), Billing(ForeignKey), payment(Bool)
* Party_participate
    - joiner(ForeignKey), is_payment(Bool)

