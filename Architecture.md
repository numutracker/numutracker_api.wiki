Artists can be added to the system one of two ways:

1. Add via import from other service
2. Add manually via MusicBrainz ID

After an artist has been added, another process runs which handles adding new releases to the system. When a new release is added, a notification needs to be created for all users who follow that artist, based on whether the release is upcoming, recent (within the past 5 months), or past (greater than 6 months ago). This method needs to take a "seed" flag, to ensure that new artists who are added don't end up adding a bunch of notifications to users who follow them.

A separate process runs to ensure that releases are up to date. This scans through any releases by `date_checked` ascending, and grabs the release from MusicBrainz.