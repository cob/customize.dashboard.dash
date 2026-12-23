<template>
  <div id="cobDashApp" class="h-full w-full">
    <div v-if="error || chooserError" class="text-center my-20 text-2xl "> {{ error }} <br> {{ chooserError }} </div>
    <Dashboard ref="dashboardInstance" v-else-if="activeDashKey" :dashboard="currentDashboard.dashboardProcessed" :menu="currentDashboard.menu" @refresh="updateQueries" :refreshFlag="refreshFlag"/>

    <Refresh :updating="processingFlag" @refresh="updateQueries" :class="this.refreshClasses" />
  </div>
</template>

<script>
  import axios from 'axios';
  import { umLoggedin } from '@cob/rest-api-wrapper';
  import * as DashFunctions from '@cob/dashboard-info';
  import { parseDashboard } from './collector.js'
  import { generateDashboardTemplate } from './template_generator.js'
  import { Handlebars } from './handlebars_setup.js'
  import Dashboard from './components/Dashboard.vue'
  import Refresh from './components/shared/Refresh.vue'
  import ComponentStatePersistence from "./model/ComponentStatePersistence";
  import { calendarRangeVar, calendarQueries } from "./model/CalendarQueries";
  import sha256 from "crypto-js/sha256";
  import { nextTick } from 'vue'

  window.CoBDasHDebug = window.CoBDasHDebug || {}
  const DEBUG = window.CoBDasHDebug
  const CONTEXT_BUILD_DEBOUNCE_MS = 200  // wait this long for other context changes before rebuilding the dashboard
  const CONTEXT_BUILD_MAX_WAIT_MS = 1000 // but never postpone a rebuild beyond this, while changes keep coming
// window.CoBDasHDebug.app = true

  const DASHBOARD_DEF = "Dashboard_v1"
  const DASHBOARD_CHOOSER = "CHOOSER"
  const CHOOSERFLAG = "MODULE>"
  const SCOPE_ACCESS_PERMISSION_KEYWORD = "ACESSO ";

  export default {
    name: 'App',
    components: { Dashboard, Refresh },

    data: () => ({
      error: "",
      chooserError: "",
      dashboardChooser: null,
      activeDashKey: null,
      dashboardName: null,
      dashboardArg: null,
      dashboardsCached: {},
      dashboardsRequested: [],
      stopContextWatcher: null,
      hashArg: "",
      refreshFlag:0,
      timeoutId: null, // Used to track update timer debounce
    }),

    created() {
      if(DEBUG.app) console.log("DASH:  APP: 1: created: bind to 'arg' var in hash arguments")
      window.cobSolutions = {};

      this.hashArg = new ComponentStatePersistence("arg")

      // Preemptively load the chooser dashboard, to be used in case there's more than one dashboard found for a given name and a given user
      if(DEBUG.app) console.log("DASH:  APP: 1: created: Requesting chooser")
      this.dashboardChooser = DashFunctions.instancesList(DASHBOARD_DEF, "name.raw:\"" + DASHBOARD_CHOOSER + "\"", 1, 0, "order", "true")

      // At the initial load we get the dashboard instance name from the custom-resource div's attribute "data-name"
      umLoggedin().then(userInfo => {
        if(DEBUG.app) console.log("DASH:  APP: 1.1: created: Requesting dashs...")
        this.updateRequestData(userInfo, document.getElementsByClassName("custom-resource")[0].getAttribute('data-name') )
        this.dashboardsRequested = DashFunctions.instancesList(DASHBOARD_DEF, this.dashboardQuery, 99, 0, "order", "false")
      })
      // Upon anchor navigation we get the dashboard instance name from the param to the 'resume' callback
      this.resumeEventListner = $('section.custom-resource').on('resume',this.resumeListener)
    },

    beforeDestroy() {
      if(DEBUG.app) console.log("DASH:  APP: 9: beforeDestroy: Stop all watchers and updates")
      this.resumeEventListner.off('resume')
      this.hashArg.stop()
      if (this.localDashboardsEvents) this.localDashboardsEvents.close()
      this.stopActiveDash()
    },

    computed: {
      dashboardQuery() {
        let dashboardName = this.dashboardName.startsWith(CHOOSERFLAG) ? this.dashboardName.substring(CHOOSERFLAG.length) : this.dashboardName;
        const accessQuery = this.userInfo.isSystem ? "" : " (groupaccess.raw:(" + this.userInfo.groupsQuery + ") OR (-groupaccess:*) )"
        const nameQuery = "( solution_menu.raw:\"" + dashboardName + "\"" + " OR name.raw:\"" + dashboardName + "\" ) "
        const query =  "(" + nameQuery + accessQuery + ")" + ( this.dashboardName.startsWith(CHOOSERFLAG) ? "" : " OR id:\"" + dashboardName + "\"" )
        if(DEBUG.app) console.log("DASH:  APP: 1.4: dashboardQuery: username='", this.userInfo.username,"'. urlDashPart=", this.urlDashPart, " query=", query)
        return query
      },

      processingFlag() {
        return this.dashboardsRequested == null
          || this.dashboardsRequested.state === 'updating'
          || this.dashboardsRequested.state === 'loading'
          || Object.values(this.dashboardsCached).filter(d => d.dashboardProcessed == null).length > 0
          || this.currentDashboard
          && (
              this.currentDashboard.contextQueries.filter(d => d.state === 'loading' || d.state === "updating" ).length > 0
              || this.currentDashboard.boardQueries.filter(d => d.state === 'loading' || d.state === "updating" ).length > 0
          )
      },

      currentDashboard() {
        if(!this.activeDashKey) return null
        if(DEBUG.app) console.log("DASH:  APP: 7: currentDashboard: update display. activeDashboardId=", this.dashboardsCached[this.activeDashKey].id)

        let cobDashAppOld = document.getElementById("cobDashAppOld")
        if(cobDashAppOld) {
          // If there's an old dash being displayed delete it in a few millis and get a smooth transition
          setTimeout(() => cobDashAppOld.remove(), 10)
        }
        return (this.dashboardsCached[this.activeDashKey])
      },


      refreshClasses() {
        let defaultClasses = "fixed top-16 left-1"
        if (cob.app.getSettings().mode() === "naked") {
          return "fixed left-[5px] top-[5px] "
        }
        return defaultClasses
      }
    },

    updated() {
      let activeDash = this.dashboardsCached[this.activeDashKey]

      if (activeDash) {
        if (this.timeoutId) {
          clearTimeout(this.timeoutId);
        }

        this.timeoutId = setTimeout(() => {
          this.stopDragDropListeners(activeDash)
          this.startDragDropListeners(activeDash)
        }, 300)
      }
    },

    watch: {
      // Monitor changes to the status of getting the Dashboard list
      'dashboardsRequested.state'(newDashboardsRequestedState) {
        if(DEBUG.app) console.log("DASH:  APP: 2: dashboardsRequested.state: newValue=",newDashboardsRequestedState)

        const handleAnonymous = () => {
          if(DEBUG.app) console.log("DASH:  APP: 2.2: dashboardsRequested.state: handleAnonymous: start")
          // If the user is anonymous it means we timed out the cookie validity. Two situations are possible:
          axios.get(document.location)
            .then(() => {
              // If we have permissions to get the current page it means we are on a server where
              // anonymous has access to custom resources. We can only redirect to root to force the auth.
              // However we save the request hash so we can restore after login
              const storedRestart = { location : window.location.hash, urlDashPart: this.urlDashPart}
              if(DEBUG.app) console.log("DASH:  APP: 2.2: dashboardsRequested.state: handleAnonymous: we can get '",document.location.toString(),"' as anonymous. Set 'urlBeforeReAuthentication' to ", storedRestart)
              localStorage.setItem("urlBeforeReAuthentication", JSON.stringify(storedRestart))
              document.location = "/"
            })
            .catch(() => {
              // otherwise we can do a reload at the same url which will fire the auth page
              document.location.reload()
            })
        }

        if (newDashboardsRequestedState === "error") {
          // Special treatment for 403 (unauthorized) error:
          if (this.dashboardsRequested.errorCode === 403) {
            if(DEBUG.app) console.log("DASH:  APP: 2: dashboardsRequested.state: error 403 ")
            // check who's the new user:
            umLoggedin().then(userInfo => {
              if (userInfo.username === "anonymous") {
                if(DEBUG.app) console.log("DASH:  APP: 2: dashboardsRequested.state: error 403 and user is anonymous. Handle it ")
                handleAnonymous()
              } else {
                if(DEBUG.app) console.log("DASH:  APP: 2: dashboardsRequested.state: error 403 and user is ",userInfo.username,". Send do '/' ")
                // Otherwise the user changed (in another tab) OR the user's groups changed OR the dashboards access groups changed: send to root !
                document.location = "/"
              }
            })
          } else {
            if(DEBUG.app) console.log("DASH:  APP: 2: dashboardsRequested.state: error getting dashboard. Response=", this.dashboardsRequested)
            this.error = "Error: error getting dashboard (" + this.dashboardsRequested.errorCode + ")"
            this.activeDashKey = null
          }
        } else if (newDashboardsRequestedState === "loading") {
          const reCheckWaitTime = 500
          setTimeout(() => {
            // If still loading after 300ms means we're stuck on anonymous trying to load a dash. For anonymous access to slower pages this value might need to be higher
            if (this.dashboardsRequested.state === "loading") {
              if(DEBUG.app) console.log("DASH:  APP: 2.1: dashboardsRequested.state: rechecking state after " + reCheckWaitTime + "ms and it's still loading")
              // check who's the new user:
              umLoggedin().then(userInfo => {
                if (userInfo.username === "anonymous") {
                  if(DEBUG.app) console.log("DASH:  APP: 2.1: dashboardsRequested.state: rechecking state after " + reCheckWaitTime + "ms and it's  still loading AND user is anonymous. Handle it ")
                  handleAnonymous()
                }
              })
            }
          }, reCheckWaitTime)
        }
      },

      //Monitor for initial load of dashboardChooser, in case there's already alternativeDashboards to be displayed (and the dashboardChooser was not ready)
      'dashboardChooser.value'(chooserDashboard) {
        if(DEBUG.app) console.log("DASH:  APP: 3: dashboardChooser.value: newValue=",chooserDashboard)
        if (chooserDashboard.length) {
          if (this.dashboardsRequested.value && this.dashboardsRequested.value.length > 1) {
            // this is the case where the dashboardRequest was handled faster than the chooserRequest and there's more than 1 dash and, therefore, it wasn't shown on the handling of the dash requests
            if(DEBUG.app) console.log("DASH:  APP: 3: dashboardChooser.value: dashboardsRequested was answered before => run here loadDashboard for dashboardsRequested=", this.dashboardsRequested.value)
            this.loadDashboard(chooserDashboard[0], this.dashboardsRequested.value);
          }
        } else {
          this.chooserError = "Error: dashboard " + DASHBOARD_CHOOSER + " was not found"
        }
      },

      "dashboardsRequested.value": {
        handler(newList) {
          if (!newList) return
          if(DEBUG.app) console.log("DASH:  APP: 4: dashboardsRequested.value: changed! Deciding what to load for dashRequestResults=[" + newList.map(l => l.id + "/" + l.name).join(",") + "]")

          if (newList.length === 0) {
            if(DEBUG.app) console.log("DASH:  APP: 4: dashboardsRequested.value: empty list. Show no dash found")
            this.error = "Error: dashboard '" + this.dashboardName + "' was not found for your user"
            this.activeDashKey = null

          } else if (newList.length === 1 && (this.dashboardName == newList[0].name[0] || this.dashboardName == newList[0].id || !this.dashboardName.startsWith(CHOOSERFLAG) )) {
            if(DEBUG.app) console.log("DASH:  APP: 4: dashboardsRequested.value: list of 1. loadDashboard for dashRequestResults=",newList[0].id)
            this.loadDashboard(newList[0], newList);

          } else {
            if(DEBUG.app) console.log("DASH:  APP: 4: dashboardsRequested.value: list with more than 1 => use chooser")
            if (this.dashboardChooser.value && this.dashboardChooser.value[0]) {
              // if we already have the dashboardChoose loaded use it, otherwise do nothing and it will be loaded once 'dashboardChooser.value' is called
              if(DEBUG.app) console.log("DASH:  APP: 4: dashboardsRequested.value: list more than 1 with chooser=", this.dashboardChooser.value[0].id)
              this.loadDashboard(this.dashboardChooser.value[0], newList);
            }
          }
        },
        deep: true
      }
    },

    methods: {
      async setDashboardVar(filterVarName, filterValue) {

        const getActiveDash = () => {
          if(!this.activeDashKey) {return}
          return this.dashboardsCached[this.activeDashKey]
        }

        const activeDashboard = getActiveDash();
        if (!activeDashboard) return;

        const statePersistence = this.$refs.dashboardInstance.statePersistence[filterVarName]

        if(statePersistence) {
          statePersistence.content = filterValue
        }

        const dashboardContext = activeDashboard.dashboardBaseContext;
        const dashboardVars = dashboardContext.vars

        this.$set(dashboardContext.vars, filterVarName, filterValue);

        await nextTick();
      },
      startDragDropListeners(activeDash) {
        const vueInstance = this
        let activeDragDropInfo = activeDash.dashboardDragDropInfo

        // Helper functions to parse data from data attributes and prefixed class names
        activeDragDropInfo.parseDataFields = function (dataFields) {
          const fieldsObject = {};
          for (const attr of dataFields) {
            if (attr.name.startsWith('data-')) {
              const key = attr.name.slice(5); // Remove "data-" prefix
              fieldsObject[key] = attr.value;
            }
          }
          return fieldsObject;
        }
        activeDragDropInfo.parseClasses = function (classList) {
          const fieldsObject = {};
          classList.forEach(cls => {
            if (cls.startsWith('dropZone')) {
              const [key, value] = cls.substring('dropZone'.length).split('-');
              if (key && value) {
                fieldsObject[key] = value;
              }
            }
            if (cls.startsWith('dragItem')) {
              const [key, value] = cls.substring('dragItem'.length).split('-');
              if (key && value) {
                fieldsObject[key] = value;
              }
            }
          })
          return fieldsObject
        }

        // Helper functions for DOM manipulation
        activeDragDropInfo.putDraggedItemOn = function(zone, dstZonePoint) {
          if (dstZonePoint == null) {
            zone.insertAdjacentElement("beforeend", activeDragDropInfo.draggedItem);
          } else {
            dstZonePoint.insertAdjacentElement("beforebegin", activeDragDropInfo.draggedItem);
          }
        }
        activeDragDropInfo.getCurrentPoint = function (dropZone, y) {
          const draggableElements = [...dropZone.querySelectorAll(".dragItem:not(.dragging)")];
          return draggableElements.reduce((closestElement, element) => {
            const elementBox = element.getBoundingClientRect();
            const offset = y - elementBox.top - elementBox.height / 2;
            if (offset < 0 && offset > closestElement.offset) {
              return { offset: offset, element: element };
            } else {
              return closestElement;
            }
          }, { offset: Number.NEGATIVE_INFINITY }).element
        }

        // Event handlers / listeners
        activeDragDropInfo.handleDragStart = function (e) {
          activeDragDropInfo.draggedItem = e.target;
          activeDragDropInfo.srcZone = activeDragDropInfo.draggedItem.parentNode;
          activeDragDropInfo.srcZonePoint = activeDragDropInfo.draggedItem.nextElementSibling;
          activeDragDropInfo.droppedOnZone = false;
          activeDragDropInfo.draggedItem.classList.add("dragging");
        }

        activeDragDropInfo.handleDragEnd = function (e) {
          activeDragDropInfo.draggedItem.style.visibility = ""
          activeDragDropInfo.draggedItem.classList.remove("dragging")
          if (activeDragDropInfo.droppedOnZone != true) {
            activeDragDropInfo.putDraggedItemOn(activeDragDropInfo.srcZone, activeDragDropInfo.srcZonePoint)
          }
        }

        activeDragDropInfo.handleDragEnter = function (e) {
          if (e && e.target) {
            if(e.target.classList && e.target.classList.contains("dropZone")) {
              if(e.target.classList.contains("dropZoneHighlight") && activeDragDropInfo.draggedItem) {
                e.target.classList.add("bg-stone-400")
              }
            }
          }
        }

        activeDragDropInfo.handleDragLeave = function (e) {
          if (e && e.target) {
            if (e.target.classList && e.target.classList.contains("dropZone")) {
              if (e.target.classList.contains("dropZoneHighlight") && activeDragDropInfo.draggedItem) {
                e.target.classList.remove("bg-stone-400")
              }
            }

          }
        }

        activeDragDropInfo.handleDragOver = function(e, dropZone) {
          e.preventDefault();
          e.dataTransfer.dropEffect = "move"
          if(dropZone.classList.contains("dropZoneHighlight")) {
            // We do nothing for now. We leave this blank for future logic (?)
          } else {
            activeDragDropInfo.dstZonePoint = activeDragDropInfo.getCurrentPoint(dropZone, e.clientY);
            activeDragDropInfo.putDraggedItemOn(dropZone, activeDragDropInfo.dstZonePoint)
          }
        }


        activeDragDropInfo.handleDragDrop = function (e, dropZone) {
          e.preventDefault();
          // If we're dropping in the origin, we ignore it.
          if (dropZone != activeDragDropInfo.srcZone || activeDragDropInfo.draggedItem.classList.contains("dragItemOverrideOrigin")) {
            // Parse dropzone data and classes
            let dropZone_data_attributes = activeDragDropInfo.parseDataFields(dropZone.attributes)
            let dropZone_class_data_attributes = activeDragDropInfo.parseClasses(dropZone.classList)
            let dropZone_html_attributes = {"dropZoneHTMLId" : dropZone.id || -1 }
            // Parse dragitem data and classes
            let dragItem_data_attributes = activeDragDropInfo.parseDataFields(activeDragDropInfo.draggedItem.attributes)
            let dragItem_class_data_attributes = activeDragDropInfo.parseClasses(activeDragDropInfo.draggedItem.classList)

            /* BUILD PREV AND NEXT CONTEXT */
            let surroundingContext = {next:{},prev:{}}
            if (!dropZone.classList.contains("dropZoneHighlight")) {
              // We attempt to build the context from the element AFTER the dragged item
              let nextElem = activeDragDropInfo.draggedItem.nextElementSibling
              let prevElem = activeDragDropInfo.draggedItem.previousElementSibling
              if (nextElem) {
                let nextElem_data_attributes = activeDragDropInfo.parseDataFields(nextElem.attributes)
                let nextElem_class_attributes = activeDragDropInfo.parseClasses(nextElem.classList)
                surroundingContext.next = Object.assign(nextElem_data_attributes, nextElem_class_attributes)
              }
              if (prevElem) {
                let prevElem_data_attributes = activeDragDropInfo.parseDataFields(prevElem.attributes)
                let prevElem_class_attributes = activeDragDropInfo.parseClasses(prevElem.classList)
                surroundingContext.prev = Object.assign(prevElem_data_attributes, prevElem_class_attributes)
              }
            }

            // Merge dictionaries and call concurrent
            let params = Object.assign(dropZone_data_attributes, dropZone_class_data_attributes,
              dragItem_data_attributes, dragItem_class_data_attributes,
              dropZone_html_attributes, surroundingContext
            )

            // Get concurrent script name
            let concur_script = activeDash.dashboardParsed.DashboardCustomize[0].DragDropConcurrent
            if (concur_script) {
              axios.post(`/integrationm/concurrent/${concur_script}`, params)
                .then(() => {
                  // Concurrent 200
                  if (dropZone != activeDragDropInfo.srcZone && dropZone.classList.contains("dropZoneHighlight")) {
                    dropZone.classList.remove("bg-stone-400")
                  } else {
                    activeDragDropInfo.dstZonePoint = activeDragDropInfo.getCurrentPoint(dropZone, e.clientY);
                    activeDragDropInfo.putDraggedItemOn(dropZone, activeDragDropInfo.dstZonePoint)
                  }
                  activeDragDropInfo.draggedItem.classList.remove("dragging")
                  activeDragDropInfo.droppedOnZone = true;


                  // UpdateOnDrop is time in seconds - needs to be converted to ms
                  let updateOnDrop = activeDash.dashboardParsed.DashboardCustomize[0].UpdateOnDrop

                  if (updateOnDrop !== null && updateOnDrop !== '' && !isNaN(updateOnDrop)) {
                    const delay = Number(updateOnDrop)

                    if (delay === 0) {
                      vueInstance.updateQueries()
                    } else {
                      setTimeout(() => {
                        vueInstance.updateQueries()
                      }, delay * 1000)
                    }
                  }

                })
                .catch(error => {
                  // Concurrent Error
                  let errorMsg = error.response.data.msg
                  if(errorMsg) {
                    cob.ui.notification.showError(errorMsg)
                  } else {
                    cob.ui.notification.showError("Invalid drop location.")
                  }
                })
            } else {
              if (dropZone != activeDragDropInfo.srcZone && dropZone.classList.contains("dropZoneHighlight")) {
                    dropZone.classList.remove("bg-stone-400")
                  } else {
                    activeDragDropInfo.dstZonePoint = activeDragDropInfo.getCurrentPoint(dropZone, e.clientY);
                    activeDragDropInfo.putDraggedItemOn(dropZone, activeDragDropInfo.dstZonePoint)
                  }
                  activeDragDropInfo.draggedItem.classList.remove("dragging")
                  activeDragDropInfo.droppedOnZone = true;
            }
          }
        }

        const dragItems = document.querySelectorAll(`.dragItem`);
        for (let dragItem of dragItems) {
          // <a> tags w/ hrefs are draggable by default
          if(dragItem.nodeName != "A" || (dragItem.nodeName == "A" && !dragItem.href)) {
            dragItem.setAttribute('draggable', true);
          }
          dragItem.addEventListener("dragstart", activeDragDropInfo.handleDragStart);
          dragItem.addEventListener("dragend", activeDragDropInfo.handleDragEnd);
        }


        const dropZones = document.querySelectorAll(`.dropZone`);
        for (let dropZone of dropZones) {
          const boundHandleDragOver = (e) => activeDragDropInfo.handleDragOver(e, dropZone);
          const boundHandleDragDrop = (e) => activeDragDropInfo.handleDragDrop(e, dropZone)

          // Add handleFuncs references to respective maps for future listener removal
          activeDragDropInfo.handleDragOverRefs.set(dropZone, boundHandleDragOver)
          activeDragDropInfo.handleDropRefs.set(dropZone, boundHandleDragDrop);

          dropZone.addEventListener("dragover", boundHandleDragOver, false);
          dropZone.addEventListener("dragenter", activeDragDropInfo.handleDragEnter);
          dropZone.addEventListener("dragleave", activeDragDropInfo.handleDragLeave);
          dropZone.addEventListener("drop", boundHandleDragDrop);
        }
      },

      stopDragDropListeners(activeDash) {
        let activeDragDropInfo = activeDash.dashboardDragDropInfo

        const dragItems = document.querySelectorAll(`.dragItem`);
        for (let dragItem of dragItems) {
          dragItem.removeEventListener("dragstart", activeDragDropInfo.handleDragStart)
          dragItem.removeEventListener("dragend", activeDragDropInfo.handleDragEnd)
        }

        /* events fired on the drop targets */
        const dropZones = document.querySelectorAll(`.dropZone`);
        for (let dropZone of dropZones) {
          dropZone.removeEventListener("dragover", activeDragDropInfo.handleDragOverRefs.get(dropZone));
          dropZone.removeEventListener("dragenter", activeDragDropInfo.handleDragEnter);
          dropZone.removeEventListener("dragleave", activeDragDropInfo.handleDragLeave);

          dropZone.removeEventListener("drop", activeDragDropInfo.handleDropRefs.get(dropZone));
        }
      },

      resumeListener(e, params) {
        //Recheck user (the user might have changed or his groups might have changed after previous load)
        umLoggedin().then(userInfo => {
          if(DEBUG.app) console.log("DASH:  APP: 1.2: resumeListener: Requesting dashs ...")
          this.updateRequestData(userInfo, params[0] )
          this.dashboardsRequested.changeArgs({ query: this.dashboardQuery })
        })
      },

      updateRequestData(userInfo, urlDashPart) {
        if(DEBUG.app) console.log("DASH:  APP: 1.3: updateRequestData: urlDashPart="+ urlDashPart)
        // Check if we are being called after a re-authentication request and, if so, redirect to the previous page the user was
        const urlBeforeReAuthentication = localStorage.getItem("urlBeforeReAuthentication")
        if (urlBeforeReAuthentication) {
          const storedValues = JSON.parse(urlBeforeReAuthentication)
          if(DEBUG.app) console.log("DASH:  APP: 1.3.1: updateRequestData: because urlBeforeReAuthentication exists use storedValues=",storedValues)
          localStorage.removeItem("urlBeforeReAuthentication")
          urlDashPart = storedValues.urlDashPart
          window.location.hash = storedValues.location
        }
        userInfo.groupsQuery = userInfo.groups.length && userInfo.groups.map(g => "\"" + g.name + "\"").join(" OR ")

        const currentUserScope = userInfo.groups.find && (userInfo.groups.find((grp) => grp.name.indexOf(SCOPE_ACCESS_PERMISSION_KEYWORD) === 0));
        if(currentUserScope) {
          userInfo.scope = currentUserScope.name.substring(SCOPE_ACCESS_PERMISSION_KEYWORD.length)
          userInfo.groupsQuery = userInfo.groupsQuery.replaceAll(userInfo.scope, "_SCOPE_")
        }

        userInfo.isSystem = userInfo.groups.length && userInfo.groups.map(g => g.name).indexOf("System") >= 0
        this.userInfo = userInfo
        this.urlDashPart = urlDashPart
        this.dashboardName = urlDashPart.split(":")[0]
        this.dashboardArg = urlDashPart.substring(this.dashboardName.length + 1)
      },

      updateQueries(forceRefresh = true) {
        this.refreshFlag++
        let dashKey = this.activeDashKey
        if(DEBUG.app) console.log("DASH:  APP: 5.5.1: updateQueries: restart watchers and queries for ", this.dashboardsCached[dashKey].id)
        if (forceRefresh) {
          this.dashboardsCached[dashKey].dashboardBaseContext.version++
          this.dashboardsRequested.update({force:true})
        }
        if (this.dashboardsCached[dashKey].solutionSiblings) this.dashboardsCached[dashKey].solutionSiblings.startUpdates({forceUpdate:forceRefresh})
        if (this.dashboardsCached[dashKey].contextQueries) this.dashboardsCached[dashKey].contextQueries.forEach(dashInfoItem => dashInfoItem.startUpdates({forceUpdate:forceRefresh}))
        if (this.dashboardsCached[dashKey].boardQueries) this.dashboardsCached[dashKey].boardQueries.forEach(dashInfoItem => dashInfoItem.startUpdates({forceUpdate:forceRefresh}))
      },

      loadDashboard(newDashEs, requestResultList) {
        if(DEBUG.app) console.log("DASH:  APP: 5: loadDashboard: called with newDashEs=",newDashEs," requestResultList=", requestResultList)

        //Calculate the key to use on a cache for each different combination of 1)url arguments AND 2) result list of IDs
        const key = this.dashboardArg + requestResultList.map(d => d.id).join("-") + JSON.stringify(this.userInfo)
        const dashKey = "H" + sha256(key).toString().replace("=", "_")

        // kept for the local-dashboards hot reload (see ensureLocalDashboardsWatcher)
        this.lastLoadArgs = { newDashEs, requestResultList }

        const getBaseContext = () => {
          if(DEBUG.app) console.log("DASH:  APP: 5.2: loadDashboard: getBaseContext: ")
          return {
            user: this.userInfo,
            arg: this.hashArg.content,
            name: this.dashboardName.startsWith(CHOOSERFLAG) ? this.dashboardName.substring(CHOOSERFLAG.length) : this.dashboardName,
            vars: { },
            version: 0
          };
        }

        const baseContextWatcher = (newBaseContext) => {
          const newBaseContextString = JSON.stringify(newBaseContext)
          if(this.dashboardsCached[dashKey].dashboardBaseContextString == newBaseContextString ) {
            return
          } else {
            this.dashboardsCached[dashKey].dashboardBaseContextString = newBaseContextString
          }
          if(DEBUG.app) console.log("DASH:  APP: 5.2.1: loadDashboard: baseContextWatcher: context changed for '", this.dashboardsCached[dashKey].id + "/" + newDashEs.name,"'. newBaseContext.vars=",JSON.stringify(newBaseContext))

          const newContext = getContext(this.dashboardsCached[dashKey])
          this.$set(this.dashboardsCached[dashKey], "dashboardContext", newContext);
        }

        const getContext = (dashboard) => {
          if(DEBUG.app) console.log("DASH:  APP: 5.3: loadDashboard: getContext: dashboard=",dashboard)

          const baseContext = dashboard.dashboardBaseContext

          // This initial code is to allow handelbars on the specifiedContext
          const specifiedContextStr = dashboard.dashboardParsed.DashboardCustomize[0].Context
          const specifiedContextParsed = specifiedContextStr ? (Handlebars.compile(specifiedContextStr))(baseContext) : {}

          // Move all contextQueries from the dashboard.contextQueries into a temporary oldContextQueries array
          let oldContextQueries = dashboard.contextQueries.splice(0)

          // Get the specifiedContext evaluated (using available functions: [list] )
          let specifiedContext
          let expression
          try {

            // For each dashInfo, we need to check if it already exists in the oldContextQueries array.
            // If it does, we stop its updates of the new one, and push the old one to the dashboard context to be reused.
            // If it does not, we push the new one to the dashboard context.
            function getActiveDashboardContextQuery(dashInfoItem) {
              const existingIndex = oldContextQueries.findIndex(
                item => item.cacheId === dashInfoItem.cacheId
              );

              if (existingIndex !== -1) {
                dashInfoItem.stopUpdates();
                const preExistingDashInfoItem = oldContextQueries.splice(existingIndex, 1)[0];
                dashboard.contextQueries.push(preExistingDashInfoItem);
                return preExistingDashInfoItem;
              }

              dashboard.contextQueries.push(dashInfoItem);
              return dashInfoItem;
            }


            function encodeEscapedCharacters(str) {
            // Due to eval and JSON.parses, the escapes specified in the context that are not used right away by functions
            // are processed, and by the time they are used in the Totals and other components, they've been processed. This makes it
            // impossible to properly escape escapes for example.
            // Ideally, what we write in the context should be treated as raw, so that the components receive exactly what
            // we wrote. To achieve this, we encode the escaped character (to "protect" it) and then decode it right before use.
              const encodeEscape = (match) => encodeURIComponent(`${match[1]}`)
              return str.replaceAll(/\\(.)/g, encodeEscape)
            }


            function list(...args) {
              const decodedArgs = args.map( a => typeof a == "string" ? decodeURIComponent(a) : a)
              const dashInfoItem = DashFunctions.instancesList(...decodedArgs)
              return getActiveDashboardContextQuery(dashInfoItem);
            }

            function distinct(...args) {
              const decodedArgs = args.map( a => typeof a == "string" ? decodeURIComponent(a) : a)
              const dashInfoItem = DashFunctions.fieldValues(...decodedArgs)
              return getActiveDashboardContextQuery(dashInfoItem);
            }

            function sum(...args) {
              const decodedArgs = args.map( a => typeof a == "string" ? decodeURIComponent(a) : a)
              const dashInfoItem = DashFunctions.fieldSum(...decodedArgs)
              return getActiveDashboardContextQuery(dashInfoItem);
            }

            function average(...args) {
              const decodedArgs = args.map( a => typeof a == "string" ? decodeURIComponent(a) : a)
              const dashInfoItem = DashFunctions.fieldAverage(...decodedArgs)
              return getActiveDashboardContextQuery(dashInfoItem);
            }

            function weightedAverage(...args) {
              const decodedArgs = args.map( a => typeof a == "string" ? decodeURIComponent(a) : a)
              const dashInfoItem = DashFunctions.fieldWeightedAverage(...decodedArgs)
              return getActiveDashboardContextQuery(dashInfoItem);
            }

            function httpGet(...args) {
              const decodedArgs = args.map( a => typeof a == "string" ? decodeURIComponent(a) : a)
              const dashInfoItem = DashFunctions.httpGet(...decodedArgs);
              return getActiveDashboardContextQuery(dashInfoItem);
            }

            function httpPost(...args) {
              const decodedArgs = args.map( a => typeof a == "string" ? decodeURIComponent(a) : a)
              const dashInfoItem = DashFunctions.httpPost(...decodedArgs);
              return getActiveDashboardContextQuery(dashInfoItem);
            }

            // The &quot; is used to decode HTML encoded double quotes, placed by Handlebars. It is not the only case and not necessary
            // But was added in early stages of development and therefore can't be removed (at the risk of breaking dashboards).
            const replacedCtx = specifiedContextParsed && specifiedContextParsed.replace ? encodeEscapedCharacters(specifiedContextParsed.replace(/&quot;/g, "\"")) : "{}"
            expression = `specifiedContext= ${replacedCtx}`;
            eval(expression);

            // Clean up oldContextQueries - clean references and stop updates
            oldContextQueries.forEach(dashInfoItem => dashInfoItem.stopUpdates())

          } catch (e) {
            console.error("Error on eval(expression)\n Expression=", expression, "\n", e)
            throw e
          }

          // Build final context with all components
          let context = specifiedContext || {}

          //IMPORTANT: this does not work for httpGet and httpPost
          const keys = Object.keys(context)
          for (const index in keys) {
            const key = keys[index]
            if (dashboard.dashboardContext && dashboard.dashboardContext[key]
              && (
                JSON.stringify(context[key]) == JSON.stringify(dashboard.dashboardContext[key])
                ||
                (
                  JSON.stringify(context[key].getterArgs) == JSON.stringify(dashboard.dashboardContext[key].getterArgs)
                  && context[key].currentState
                  && context[key].currentState != "cached"
                  && context[key].currentState != "ready"
                )
              )
            ) {
              context[key] = dashboard.dashboardContext[key]
            }
          }
          context = { dashboardId: dashboard.id, ...baseContext, ...context }
          // Add a copy of dashboardsRequested result in case we need Chooser to display alternatives
          context.dashboards = this.dashboardsRequested.value.slice().reverse();

          return context;
        }

        const rebuildIfContextChanged = () => {
          const cached = this.dashboardsCached[dashKey]
          if (!cached || this.activeDashKey !== dashKey) return // dashboard was stopped meanwhile
          const newContextString = JSON.stringify(cached.dashboardContext)
          if(cached.dashboardContextString == newContextString ) {
            return
          } else {
            cached.dashboardContextString = newContextString
          }
          if(DEBUG.app) console.log("DASH:  APP: 5.3.1: loadDashboard: contextWatcher: context changed for '", cached.id + "/" + newDashEs.name,"'. newContext=",cached.dashboardContext)

          const newProcessed = buildDashboard(cached)
          this.$set(cached, "dashboardProcessed", newProcessed);
        }

        // Each change of the context (typically one of its queries answering) rebuilds and re-renders the whole
        // dashboard, which is the expensive part when the context holds big lists. The queries of a dashboard
        // usually answer within a short window of each other, so a change only schedules a rebuild and later
        // changes inside that window join it (never postponing it beyond CONTEXT_BUILD_MAX_WAIT_MS).
        const contextWatcher = () => {
          const cached = this.dashboardsCached[dashKey]
          clearTimeout(cached.contextBuildTimer)
          if (!cached.contextBuildFirst) cached.contextBuildFirst = Date.now()
          const wait = Math.max(0, Math.min(CONTEXT_BUILD_DEBOUNCE_MS, cached.contextBuildFirst + CONTEXT_BUILD_MAX_WAIT_MS - Date.now()))
          cached.contextBuildTimer = setTimeout(() => { cached.contextBuildFirst = null; rebuildIfContextChanged() }, wait)
        }

        const buildDashboard = (dashboard) => {
          if(DEBUG.app) console.log("DASH:  APP: 5.4: loadDashboard: buildDashboard: dashboard=",dashboard)

          let dashStr
          try {
            dashStr = dashboard.dashboardProcessor(dashboard.dashboardContext)
          } catch (e) {
            console.error("DASH: Error executing 'dashboard.dashboardProcessor(dashboard.dashboardContext)'. Note: `dashboardProcessor` was compiled from 'dashboard.dashboardTemplate'  ", e, dashboard, dashboard.dashboardTemplate.replaceAll("\\n","\n").replaceAll('\\"','"'))
            throw e
          }

          while(dashStr.match(/,\s*]/)) {
            dashStr = dashStr.replaceAll(/,\s*]/g, "]") // Every last comma in array are removed
          }
          dashStr = dashStr.replaceAll(/(,(\s*))+/g, ",$2") //  Also remove double comma in the resulting arrays (maintain the spaces in case normal text with commas)
          dashStr = dashStr.replaceAll(/(?<!\\)\n/g, "\\n") // escapes newlines
          dashStr = dashStr.replaceAll(/	/g,"\\t") //escapes literal tabs
          let dash
          try {
            dash = JSON.parse(dashStr)
          } catch (e) {
            console.error("DASH: Error parsing processed dash from string to json (use ' instead of \" - or escape the \"s ).", e, dashboard,"\n", dashStr.replaceAll("\\n","\n"))
            throw e
          }

          // Move all boardQueries from dashboard.boardQueries into a temporary oldBoardQueries array.
          // Each query built below goes through getActiveBoardQuery, which reuses the equivalent query
          // from the previous build (same cacheId) instead of starting a new one. The ones left unused
          // are stopped at the end of this function (or by the next build, if this one throws).
          if (dashboard.oldBoardQueries) dashboard.oldBoardQueries.forEach(dashInfoItem => dashInfoItem.stopUpdates())
          const oldBoardQueries = dashboard.boardQueries.splice(0)
          dashboard.oldBoardQueries = oldBoardQueries

          // Register a query of a board component so that it can be stopped/reused on the next build.
          // IMPORTANT: every query created for a component MUST go through here, otherwise nothing ever
          // stops it and each rebuild of the dashboard leaves behind one more self-rescheduling poller.
          function getActiveBoardQuery(dashInfoItem) {
            const existingIndex = oldBoardQueries.findIndex(
              item => item.cacheId === dashInfoItem.cacheId
            );

            if (existingIndex !== -1) {
              dashInfoItem.stopUpdates();
              const preExistingDashInfoItem = oldBoardQueries.splice(existingIndex, 1)[0];
              dashboard.boardQueries.push(preExistingDashInfoItem);
              return preExistingDashInfoItem;
            }

            dashboard.boardQueries.push(dashInfoItem);
            return dashInfoItem;
          }

          // Add extra info to structure
          dash.dashboardContext = dashboard.dashboardContext
          for (let b of dash["Board"]) {
            for (let c of b.Component) {
              c.vars = dashboard.dashboardContext.vars

              if (c.Component === "Menu") {
                c.Text.forEach(t => {
                  // If Attention is configured for this menu line then add attention status as user check
                  if (t["TextCustomize"][0]["TextAttention"]) {
                    t["TextCustomize"][0].AttentionInfo = getActiveBoardQuery(DashFunctions.instancesList("Dashboard-Attention", "name.raw:" + t["TextCustomize"][0]["TextAttention"], 1, 0, "", "", { validity: 300 }))
                  }
                })
              } else if (c.Component === "Totals") {
                for (let l of c.Line) {
                  l.Value = l.Value.map(v => {
                  v.Arg.forEach( arg => arg.Arg = typeof arg.Arg == 'string' ? decodeURIComponent(arg.Arg) : arg.Arg )
                    if (v.Arg[2] && v.Arg[2].Arg.startsWith("{")) {
                      eval("v.Arg[2]['Arg']="+ v.Arg[2]['Arg'])
                    }
                    // If Attention is configured for this value line then add attention status as user check
                    if (v["ValueCustomize"][0]["ValueAttention"]) {
                      v["ValueCustomize"][0].AttentionInfo = getActiveBoardQuery(DashFunctions.instancesList("Dashboard-Attention", "name.raw:" + v["ValueCustomize"][0]["ValueAttention"], 1, 0, "", "", { validity: 300 }))
                    }

                    if (v.Value === 'Label') {
                      v.dash_info = { value: v.Arg[0].Arg, state: "ready" }
                    } else if (v.Value === 'link') {
                      v.dash_info = { value: v.Arg[1].Arg, href: v.Arg[0].Arg, state: "ready", isLink: true }
                    } else {
                      // add dash-info values in Totals
                      v.dash_info = getActiveBoardQuery(DashFunctions[v.Value].apply(this, v['Arg'].map(a => a['Arg']))) // Return DashInfo, which is used by the component
                    }
                    return v
                  })
                }
              } else if (c.Component == "Hierarchy") {
                let sortOpt = c.SortFieldName ? c.SortFieldName: ""
                c.dash_info = getActiveBoardQuery(DashFunctions.instancesList(c.DefinitionNameHierarchy, c.FilterHierarchy, 1000, 0, sortOpt, "true", { validity: 300 } ))

                c.dash_info_inputs = { value: [], state: "ready" }
                if (c.InputVarHierarchy && c.vars[c.InputVarHierarchy]) {
                  let inputQuery = c.vars[c.InputVarHierarchy]
                  c.dash_info_inputs = getActiveBoardQuery(DashFunctions.instancesList(c.DefinitionNameHierarchy, c.FilterHierarchy + " " + inputQuery, 1000, 0, sortOpt, "true", { validity: 300 } ))
                }

              } else if (c.Component === "Calendar") {
                // The queries depend on the date range being shown, which the Calendar publishes in a var
                const range = c.vars[calendarRangeVar(c)]
                const queries = range ? calendarQueries(c, range) : []
                c.Events.forEach((e, i) => {
                  e.dash_info = queries[i]
                    ? getActiveBoardQuery(DashFunctions.instancesList(e.Definition, queries[i], 800, 0, "", "", { validity: 300 }))
                    : { value: [], state: "ready" }
                })
              }
            }
          }

          // Clean up oldBoardQueries - stop the queries of the previous build that were not reused
          oldBoardQueries.forEach(dashInfoItem => dashInfoItem.stopUpdates())
          dashboard.oldBoardQueries = []

          return dash
        }

        const siblingsWatcher = (newSiblings, force=false) => {
          const newSiblingsString = JSON.stringify(newSiblings)
          if(!force && this.dashboardsCached[dashKey].solutionSiblingsString == newSiblingsString ) {
            return
          } else {
            this.dashboardsCached[dashKey].solutionSiblingsString = newSiblingsString
          }

          if(DEBUG.app) console.log("DASH:  APP: 5.4.1: loadDashboard: siblingsWatcher: changed. newSiblings==[" + (newSiblings && newSiblings.map(l => l.id + "/" + l.name).join(",") || "") + "]")

          let menu = []
          // only add menu entries in case there's more then 1 dashboard for this solution
          if (newSiblings && newSiblings.length > 0) {
            // Start by adding a menu entry to show the CHOOSER with all the dashboards available
            menu.push({
              name: '<i class="fa-solid fa-table-cells-large"></i>',
              href: "#/cob.custom-resource/" + CHOOSERFLAG + newSiblings[0].solution_menu[0] + "/dash",
              active: this.dashboardChooser.value && newDashEs.id === this.dashboardChooser.value[0].id
            })

            // Add each of the sibling dashboards
            for (let i = newSiblings.length - 1; i >= 0; i--) {
              const item = newSiblings[i]
              menu.push({
                name: item.name[0],
                href: "#/cob.custom-resource/" + item.id + "/dash",
                active: newDashEs.id === item.id
              })
            }
          }
          // Set the menu and solution for the dashboard being processed
          this.$set(this.dashboardsCached[dashKey], "menu", menu);
        }

        const activateDash = (reactivate) => {
          if(DEBUG.app) console.log("DASH:  APP: 5.5: loadDashboard: activateDash: restart watchers and queries for ", this.dashboardsCached[dashKey].id)

          // Restart context and sibling Watchers before
          this.dashboardsCached[dashKey].stopBaseContextWatcher = this.$watch("dashboardsCached." + dashKey + ".dashboardBaseContext", baseContextWatcher, { deep: true });
          this.dashboardsCached[dashKey].stopContextWatcher = this.$watch("dashboardsCached." + dashKey + ".dashboardContext", contextWatcher, { deep: true });
          this.dashboardsCached[dashKey].stopSiblingsWatcher = this.$watch("dashboardsCached." + dashKey + ".solutionSiblings.value", siblingsWatcher, { deep: true });

          // Call siblingsWathcer to setup siblings with current siblings (in case there's no change that will call the siblingsWatcher)

          //Activate new dashboard
          this.activeDashKey = dashKey;

          // Update any queries defined in siblings, context and boards
          if(reactivate) this.updateQueries(false)

          const solutionName = this.dashboardsCached[dashKey].solution_menu;
          document.title = (solutionName ? solutionName + " | " : "") + this.dashboardsCached[dashKey].dashboardParsed.Name

          // Set the last visited dash in order to show it in case of a login without specific dashboard destination
          let currentLastDash = localStorage.getItem(this.userInfo.username + "-lastDash");
          let menuUpdateNeeded = false
          if(currentLastDash != this.dashboardsCached[dashKey].urlDashPart) {
            localStorage.setItem(this.userInfo.username + "-lastDash", this.dashboardsCached[dashKey].urlDashPart);
            menuUpdateNeeded = true
          }

          if(menuUpdateNeeded) cob.app.publish('updated-app-info', { rebuildMenu: true });
        }

        const reportError = (error) => {
          this.error = error;
          this.activeDashKey = null
          localStorage.setItem(this.userInfo.username + "-lastDash", "");
          if (cob.app && cob.app.publish) {
            cob.app.publish('updated-app-info', {rebuildMenu: true});
          }
        }

        const buildDragDropInfo = () => {
          return {
            handleDropRefs: new Map(),
            handleDragOverRefs: new Map(),
            draggedItem: undefined,
            srcZone: undefined,
            srcZonePoint: undefined,
            dstZonePoint: undefined,
            droppedOnZone: false,
          }
        }

        // Add entry to window.cobSolutions map and ask _menus.js to mark the current active solution.
        // markActiveSolution is defined by the customizations bundle (_menus.js), outside this app: if that
        // bundle did not load, the menu marking is lost but the dashboard must still render, so never let
        // this call abort loadDashboard
        window.cobSolutions[this.dashboardName] = requestResultList[0].solution_sigla && requestResultList[0].solution_sigla[0]
        if (typeof window.markActiveSolution === 'function') {
          try {
            window.markActiveSolution()
          } catch (e) {
            if(DEBUG.app) console.log("DASH:  APP: 5: loadDashboard: markActiveSolution failed. e=", e)
          }
        } else if(DEBUG.app) {
          console.log("DASH:  APP: 5: loadDashboard: window.markActiveSolution is not defined (customizations _menus.js not loaded?)")
        }

        this.error = ""
        this.stopActiveDash()

        if (this.dashboardsCached[dashKey] !== undefined && this.dashboardsCached[dashKey].version === newDashEs.version) {
          if(DEBUG.app) console.log("DASH:  APP: 5: loadDashboard: dashboard previously processed. Activate newDashId=", newDashEs.id)
          activateDash(true)
        } else {
          // If the dashKey property doesn't exist or it changed version then this is the first time we display this dashboard (at this version) and we need to build it from scratch
          if(DEBUG.app) console.log("DASH:  APP: 5: loadDashboard: first processing of ", newDashEs.id)
          axios.get("/recordm/recordm/instances/" + newDashEs.id)
            .then(resp => {
              try {
                // In dev, the devserver serves dashboards represented in the repo and marks them
                // with this header: watch for edits and rebuild in place (hot reload)
                if (resp.headers && resp.headers["x-cob-local-dashboard"]) this.ensureLocalDashboardsWatcher()

                let dash = {};

                let solution, solution_menu
                if(newDashEs.id == this.dashboardChooser.value[0].id) {
                  solution = this.dashboardsRequested.value[0].solution
                  solution_menu = this.dashboardsRequested.value[0].solution_menu
                } else {
                  solution = newDashEs.solution
                  solution_menu = newDashEs.solution_menu
                }
                dash.dashKey = dashKey;
                dash.id = newDashEs.id;
                dash.solution_menu = solution_menu;
                dash.urlDashPart = this.urlDashPart;
                dash.version = newDashEs.version;
                dash.contextQueries = []
                dash.boardQueries = []
                dash.dashboardParsed = parseDashboard(resp.data);
                if(DEBUG.app) console.log("DASH:  APP: 5.1: loadDashboard: generateDashboardTemplate: dashboardParsed=", dash.dashboardParsed)
                dash.dashboardTemplate = generateDashboardTemplate(dash.dashboardParsed);
                dash.dashboardProcessor = Handlebars.compile(dash.dashboardTemplate)
                dash.dashboardBaseContext = getBaseContext();
                dash.dashboardContext = getContext(dash);
                dash.dashboardProcessed = buildDashboard(dash);
                dash.solutionSiblings = DashFunctions.instancesList(DASHBOARD_DEF, "solution.raw:\"" + solution + "\"" + (this.userInfo.isSystem ? "" : " AND ( groupaccess.raw:(" + this.userInfo.groupsQuery + ") OR (-groupaccess:*)  )" ) , 102, 0, "order", "false", { validity: 600 });
                dash.dashboardDragDropInfo = buildDragDropInfo()
                this.$set(this.dashboardsCached, dashKey, dash);
                activateDash(false)
              }
              catch (e) {
                if(DEBUG.app) console.log("DASH:  APP: 5: loadDashboard: Exception processing dash. e=", e)
                reportError("Error: error building dashboard " + newDashEs.id)
              }
            })
            .catch((e) => {
              if(DEBUG.app) console.log("DASH:  APP: 5: loadDashboard: error getting dash. e=", e)
              if (e.response && e.response.status && e.response.status === 403) {
                this.error = "New authorization required...";
              } else {
                reportError("Error: error getting dashboard " + newDashEs.id)
              }
            });
        }
      },

      ensureLocalDashboardsWatcher() {
        // Dev only (the events endpoint exists only on the devserver middleware): on each edit of
        // the local repo representation, rebuild the active dashboard in place instead of a full
        // browser reload. Filter/var state survives via the url-hash persistence.
        if (this.localDashboardsEvents) return
        if(DEBUG.app) console.log("DASH:  APP: ensureLocalDashboardsWatcher: subscribing to local dashboards edit events")
        this.localDashboardsEvents = new EventSource("/recordm/recordm/local-dashboards/events")
        this.localDashboardsEvents.onmessage = () => {
          if (!this.lastLoadArgs) return
          if(DEBUG.app) console.log("DASH:  APP: local dashboards changed -> rebuilding active dashboard")
          if (this.activeDashKey) {
            const dashKey = this.activeDashKey
            this.stopActiveDash()
            this.activeDashKey = null
            this.$delete(this.dashboardsCached, dashKey)
          }
          this.loadDashboard(this.lastLoadArgs.newDashEs, this.lastLoadArgs.requestResultList)
        }
      },

      stopActiveDash() {
        // If current dash exists stop its Context & Siblings Watcher
        const activeDash = this.dashboardsCached[this.activeDashKey]
        if (activeDash) {
          if(DEBUG.app) console.log("DASH:  APP: 6: stopActiveDash: stopping watchers and queries for dashboard=", activeDash.id)
          this.stopDragDropListeners(activeDash)
          activeDash.stopBaseContextWatcher()
          activeDash.stopContextWatcher()
          activeDash.stopSiblingsWatcher()
          clearTimeout(activeDash.contextBuildTimer)
          activeDash.contextBuildFirst = null

          // Stop sibling query and any queries defined in context, if present
          activeDash.solutionSiblings.stopUpdates()
          if (activeDash.contextQueries) activeDash.contextQueries.forEach(dashInfoItem => dashInfoItem.stopUpdates())
          if (activeDash.boardQueries) activeDash.boardQueries.forEach(dashInfoItem => dashInfoItem.stopUpdates())
        }
      }
    }
  }
</script>
