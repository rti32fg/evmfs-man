..
   SPDX-License-Identifier: AGPL-3.0-or-later

   -------------------------------------------------------
   Copyright © 2024, 2025, 2026
               Pellegrino Prevete

   All rights reserved
   -------------------------------------------------------

   This program is free software: you can redistribute it
   and/or modify it under the terms of the
   GNU Affero General Public License as published by
   the Free Software Foundation, either version 3 of the
   License, or (at your option) any later version.

   This program is distributed in the hope that it will
   be useful, but WITHOUT ANY WARRANTY; without even the
   implied warranty of MERCHANTABILITY or FITNESS FOR A
   PARTICULAR PURPOSE.
   See the GNU Affero General Public License
   for more details.

   You should have received a copy of the
   GNU Affero General Public License
   along with this program.
   If not, see <https://www.gnu.org/licenses/>.

.. role:: man(strong)
.. role:: command(strong)
.. role:: subcommand(strong)

===============
evmfs.js
===============

-----------------------------------------
Ethereum Virtual Machine File System
-----------------------------------------
:Version: evmfs.js |version|
:Manual section: 1


Synopsis
========

:command:`evmfs.js` *[options]* *command* *[files]*


Description
===========

evmfs.js is the reference Javascript implementation
of the Ethereum Virtual Machine File System (EVMFS),
a distributed, undeletable, uncensorable,
network-indipendent file system running
on Ethereum Virtual Machine (EVM) compatible
blockchain networks.


Commands
=========

:subcommand:`get` *[uri]*

  Downloads the resource at the input 'evmfs://...' URI.
  The *-o* (*--output-file*) must be provided with
  a file path as argument in order to save the file on
  the computer and do not print it on standard output.


:subcommand:`publish` *[path]*

  Publishes the input files on the Ethereum Virtual
  Machine File System.


:subcommand:`status` ( *[path-or-uri]* )

  Without arguments it returns information about
  data managed by the client,
  with arguments it returns information about
  the file managed by the client.


Options
========

-m call-method, --call-method method

  Can be standalone or 'bulk'.


-r retries-max, --retries-max retries-max

  Maximum number of retries before
  considering the call failed.


-T call-timeout, --call-timeout timeout

  Maximum number of milliseconds before
  declaring the call failed.


-P tasks-parallel, --tasks-parallel number

  Tasks to perform in parallel.


Get options
=================

-o output-file, --output-file path

  Name of the file in which to save the downloaded resource.


Publish options
====================

-L answer, --lock-only answer

  Skip check and publish and only lock the file.
  Answer can be 'y' or 'n'.


Contract options
=================

-A fs-address, --fs-address address

  Address of the EVM File System
  *FileSystem* contract on the network.


-B ll-address, --ll-address address

  Address of the *LengthLock* contract
  on the network.


-V fs-version, --fs-version version

  Version of the target EVM file
  system contract.


LibEVM options
===============

-u, --user-level

  Whether to retrieve file system
  address from user directory or custom
  deployment.


-d deployments-dir, --deployments-dir dir

  Contracts deployments directory.


-n network, --network network

  An EVM network name, chain ID (preferred)
  or RPC url.


Credentials options
====================

-N wallet-name, --wallet-name name

  Wallet name.


-w wallet-path, --wallet-path path

  Wallet path.


-p wallet-password, --wallet-password path

  Wallet password path.


-s wallet-seed, --wallet-seed path

Wallet seed path.


-k api-key, --api-key path

  Etherscan-like service key.


Application options
====================

-W cache-dir, --cache-dir path

  Location where to temporary store
  the program resource.


-h, --help

  Display help message.


-c, --color

  Enable color output.


-v, --verbose

  Enable verbose output.


Bugs
====

https://github.com/themartiancompany/evmfs.js/-/issues

Copyright
=========

Copyright Pellegrino Prevete. AGPL-3.0.

See also
========

:man:`evmfs-get.js`

  Get sub-command as a standalone command.

:man:`evmfs-publish.js`

  Publish sub-command as a standalone command.

:man:`evmfs-status.js`

  Status sub-command as a standalone command.

.. include:: variables.rst
