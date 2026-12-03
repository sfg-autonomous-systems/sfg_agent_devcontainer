# Third-Party Software Notices

This software incorporates or modifies third-party open-source software. The following sections provide attribution, copyright notices, and license terms for these components.

## [jetson-stats](https://github.com/rbonghi/jetson_stats)

* **Author:** Raffaello Bonghi
* **License:** AGPL-3.0
* **Affected Directories/Files:** 
    * [`jtop_env_ignore_runtime_warnings.patch`](patches/nvidia-jetson/jtop_env_ignore_runtime_warnings.patch): Contains modified lines from [`jtop_env.sh`](https://github.com/rbonghi/jetson_stats/blob/master/scripts/jtop_env.sh).

### License Notice

    Copyright (C) Raffaello Bonghi
    
    This program is free software: you can redistribute it and/or modify
    it under the terms of the GNU Affero General Public License as published
    by the Free Software Foundation, either version 3 of the License, or
    (at your option) any later version.
    
    This program is distributed in the hope that it will be useful,
    but WITHOUT ANY WARRANTY; without even the implied warranty of
    MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
    GNU Affero General Public License for more details.
    
    You should have received a copy of the GNU Affero General Public License
    along with this program.  If not, see <https://www.gnu.org/licenses/>.

## [rosdep](https://github.com/ros-infrastructure/rosdep)

* **Author:** Tully Foote, Willow Garage, Inc.
* **License:** BSD-3-Clause
* **Affected Directories/Files:** 
    * [`rosdep_update_default_rosdistro.patch`](patches/rosdep_update_default_rosdistro.patch): Contains modified lines from [`main.py`](https://github.com/ros-infrastructure/rosdep/blob/0.27.0/src/rosdep2/main.py).

### License Notice

    Copyright (c) 2009, Willow Garage, Inc.
    All rights reserved.
    
    Redistribution and use in source and binary forms, with or without
    modification, are permitted provided that the following conditions are met:
    
        * Redistributions of source code must retain the above copyright
          notice, this list of conditions and the following disclaimer.
        * Redistributions in binary form must reproduce the above copyright
          notice, this list of conditions and the following disclaimer in the
          documentation and/or other materials provided with the distribution.
        * Neither the name of the Willow Garage, Inc. nor the names of its
          contributors may be used to endorse or promote products derived from
          this software without specific prior written permission.
    
    THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS"
    AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE
    IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE
    ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT OWNER OR CONTRIBUTORS BE
    LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR
    CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF
    SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS
    INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN
    CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE)
    ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE
    POSSIBILITY OF SUCH DAMAGE.
