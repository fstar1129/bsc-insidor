<template>
  <!--card-form-->
  <div id="transaction-config-card" class="card cardlabel sticky-top align-top">
    <div class="expander" @click="isExpand = !isExpand">
      <h2>
        <span :style="{ color: this.$route.params.address ? 'red' : '' }">
          {{ this.$route.params.address ? tokenDetails.symbol : "Configuration" }}
        </span>
      </h2>
      <font-awesome-icon
        icon="fa-solid fa-chevron-down"
        :class="{ 'icon-rotate': isExpand === true }"
      />
    </div>
    <div
      v-if="isCopyTrading()"
      class="card-body"
      :class="{ 'is-expand': isExpand === true }"
    >
      <div class="d-flex flex-wrap">
        <div class="col-lg-6 pe-lg-3">
          <div class="d-flex">
            <div class="" style="margin-right: 8px; margin-top: 3px">
              <h2 class="m-0">Buy</h2>
            </div>
          </div>
          <div class="d-flex flex-wrap mt-2">
            <div class="col-lg-6 pe-lg-3 col-sm-12 col-12">
              <div class="">
                <label class="form-label"
                  >{{ getNetwork().currency }} Amount<img
                    class="ms-lg-2 pointer"
                    src="img/info-card.svg"
                    onclick="Intercom('showArticle', 6208171)"
                /></label>
                <input
                  v-model="config.buyAmount"
                  type="text"
                  class="form-control"
                  placeholder=""
                />
              </div>
            </div>
            <div class="col-lg-6 ps-lg-3 col-sm-12 col-12 mobile-mt">
              <div class="d-flex align-items-center dm">
                <input
                  v-model="config.isBuyInstant"
                  id="check"
                  class="form-check-input"
                  type="checkbox"
                  value=""
                  aria-label="..."
                />
                <label class="me-2 m-0 ps-3" for="check">Buy Instant</label>
                <img
                  class="ms-lg-2 pointer"
                  src="img/info-card.svg"
                  onclick="Intercom('showArticle', 6208167)"
                />
              </div>
              <div class="d-flex align-items-center dm mt-1">
                <input
                  v-model="config.isBuySameAmount"
                  id="check2"
                  class="form-check-input"
                  type="checkbox"
                  value=""
                  aria-label="..."
                />
                <label class="me-2 m-0 ps-3" for="check2">Same Amount</label>
                <img
                  class="ms-lg-2 pointer"
                  src="img/info-card.svg"
                  onclick="Intercom('showArticle', 6208171)"
                />
              </div>
              <div class="d-flex align-items-center dm mt-1">
                <input
                  v-model="config.isBuyOnce"
                  id="check3"
                  class="form-check-input"
                  type="checkbox"
                  value=""
                  aria-label="..."
                />
                <label class="me-2 m-0 ps-3" for="check3">Buy Once</label>
                <img
                  class="ms-lg-2 pointer"
                  src="img/info-card.svg"
                  onclick="Intercom('showArticle', 6208176)"
                />
              </div>
            </div>
          </div>
          <div class="d-flex flex-wrap mt-2">
            <div class="col-lg-6 pe-3">
              <div class="">
                <label class="form-label"
                  >Normal Gas Multiplier<img
                    class="ms-lg-2 pointer"
                    src="img/info-card.svg"
                    onclick="Intercom('showArticle', 6208167)"
                /></label>
                <input
                  v-model="config.buyGasMultiplier"
                  type="text"
                  class="form-control"
                  placeholder=""
                />
              </div>
              <div class="">
                <label class="form-label"
                  >Frontrun Gas Multiplier<img
                    class="ms-lg-2 pointer"
                    src="img/info-card.svg"
                    onclick="Intercom('showArticle', 6208167)"
                /></label>
                <input
                  v-model="config.buyFastGasMultiplier"
                  type="text"
                  class="form-control"
                  placeholder=""
                />
              </div>
            </div>
            <div class="col-lg-6">
              <div class="">
                <label class="form-label"
                  >Frontrun Gas Multiplier<img
                    class="ms-lg-2 pointer"
                    src="img/info-card.svg"
                    onclick="Intercom('showArticle', 6208167)"
                /></label>
                <input
                  v-model="config.buyFastGasMultiplier"
                  type="text"
                  class="form-control"
                  placeholder=""
                />
              </div>
            </div>
          </div>
        </div>
        <div class="col-lg-6 mobile-mt">
          <div class="d-flex" style="margin-top: 3px">
            <h2 class="m-0">Sell</h2>
          </div>
          <div class="d-flex flex-wrap mt-2">
            <div class="col-lg-12 pe-3">
              <div class="d-flex flex-wrap">
                <div class="col-lg-6 pe-3">
                  <div class="">
                    <label class="form-label"
                      >Threshold<img
                        class="ms-lg-2 pointer"
                        src="img/info-card.svg"
                        onclick="Intercom('showArticle', 6208182)"
                    /></label>
                    <input
                      v-model="config.sellThreshold"
                      type="text"
                      class="form-control"
                      placeholder=""
                    />
                  </div>
                </div>
                <div class="col-lg-6 ps-lg-3 col-sm-12 col-12 mobile-mt">
                  <div class="d-flex align-items-center dm">
                    <input
                      v-model="config.isSellOnWarn"
                      id="checksellinstant"
                      class="form-check-input"
                      type="checkbox"
                      value=""
                      aria-label="..."
                    />
                    <label class="me-2 m-0 ps-3" for="checksellinstant"
                      >Sell Instant</label
                    >
                    <img
                      class="ms-lg-2 pointer"
                      src="img/info-card.svg"
                      onclick="Intercom('showArticle', 6208184)"
                    />
                  </div>
                  <div class="d-flex align-items-center dm mt-3">
                    <input
                      v-model="config.isSellSameAmount"
                      id="checksameamount"
                      class="form-check-input"
                      type="checkbox"
                      value=""
                      aria-label="..."
                    />
                    <label class="me-2 m-0 ps-3" for="checksameamount"
                      >Same Amount</label
                    >
                    <img
                      class="ms-lg-2 pointer"
                      src="img/info-card.svg"
                      onclick="Intercom('showArticle', 6208193)"
                    />
                  </div>
                </div>
              </div>
              <div class="d-flex flex-wrap mt-2">
                <div class="col-lg-6 pe-3">
                  <div class="">
                    <label class="form-label"
                      >Normal Gas Multiplier<img
                        class="ms-lg-2 pointer"
                        src="img/info-card.svg"
                        onclick="Intercom('showArticle', 6208184)"
                    /></label>
                    <input
                      v-model="config.sellGasMultiplier"
                      type="text"
                      class="form-control"
                      placeholder=""
                    />
                  </div>
                </div>
                <div class="col-lg-6">
                  <div class="">
                    <label class="form-label"
                      >Frontrun Gas Multiplier<img
                        class="ms-lg-2 pointer"
                        src="img/info-card.svg"
                        onclick="Intercom('showArticle', 6208184)"
                    /></label>
                    <input
                      v-model="config.sellFastGasMultiplier"
                      type="text"
                      class="form-control"
                      placeholder=""
                    />
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
    <div v-else class="card-body" :class="{ 'is-expand': isExpand === true }">
      <div class="d-flex flex-wrap">
        <div class="col-lg-6 pe-lg-3">
          <div class="d-flex">
            <div class="" style="margin-right: 8px; margin-top: 3px">
              <h2 class="m-0">Buy</h2>
            </div>
            <div
              class="col-lg-5 d-flex align-items-center"
              :style="getLevel().canSnipe() ? '' : 'visibility: hidden;'"
            >
              <label
                class="form-label"
                style="margin-right: 6px !important; margin-top: 6px !important"
                >On
                <img
                  id="help-buy-on"
                  class="pointer ms-lg-2"
                  src="img/info-card.svg"
                  data-toggle="tooltip"
                  data-placement="bottom"
                  title="Trigger buy on this function"
                  onclick="Intercom('showArticle', 6020973)"
                />
              </label>
              <input
                style="margin-top: 0px"
                v-model="config.buyOn"
                type="text"
                class="form-control"
                placeholder=""
              />
            </div>
            <a
              v-if="canWatch"
              @click="handleWatch"
              data-mdb-placement="bottom"
              title="Watch"
              style="margin-left: 10px"
            >
              <img
                v-if="isWatch"
                style="width: 30px; height: 30px"
                class="action-icon"
                src="img/unobserve.svg"
              />
              <img
                v-else
                style="width: 30px; height: 30px"
                class="action-icon"
                src="img/observe.svg"
              />
              <span v-if="isWatch">Watching...</span>
            </a>

          </div>
          <div class="d-flex flex-wrap mt-2">
            <div class="col-lg-6 pe-lg-3 col-sm-12 col-12">
              <div class="">
                <label class="form-label"
                  >{{ getNetwork().currency }} Amount</label
                >
                <input
                  v-model="config.buyAmount"
                  type="text"
                  class="form-control"
                  placeholder=""
                />
              </div>
            </div>
            <div class="col-lg-6 col-sm-12 col-12">
              <div class="">
                <label class="form-label">PK or Auto-disperse Limit</label>
                <input
                  v-model="config.unclogOrPK"
                  type="text"
                  class="form-control"
                  placeholder=""
                />
              </div>
            </div>
          </div>
          <div v-if="getLevel().canSnipe()" class="d-flex flex-wrap mt-2">
            <div class="col-lg-6 pe-3">
              <!-- <div class="">
                <label class="form-label"
                  >Normal Gas Multiplier<img
                    class="ms-lg-2 pointer"
                    src="img/info-card.svg"
                    onclick="Intercom('showArticle', 6021015)"
                /></label>
                <input
                  v-model="config.buyGasMultiplier"
                  type="text"
                  class="form-control"
                  placeholder=""
                />
              </div> -->
              <div class="">
                <label class="form-label"
                  >Buy Percent for Auto<img
                    class="ms-lg-2 pointer"
                    src="img/info-card.svg"
                    onclick="Intercom('showArticle', 6021015)"
                /></label>
                <input
                  v-model="config.Buypercent"
                  type="text"
                  class="form-control"
                  placeholder=""
                />
              </div>
            </div>
            <div class="col-lg-6">
              <div class="">
                <label class="form-label"
                  >Tx number on a bundle<img
                    class="ms-lg-2 pointer"
                    src="img/info-card.svg"
                    onclick="Intercom('showArticle', 6208153)"
                /></label>
                <input
                  v-model="config.Autotxmin"
                  type="text"
                  class="form-control"
                  placeholder=""
                />
              </div>
            </div>
            <div class="d-flex flex-wrap mt-2">
              <div class="col-lg-6 pe-3">
                <div class="">
                  <label class="form-label">Initial Pool ETH Amount</label>
                  <input
                    v-model="config.initialPoolETHAmount"
                    type="text"
                    class="form-control"
                    placeholder=""
                  />
                </div>
              </div>
              <div class="col-lg-6">
                <div class="">
                  <label class="form-label">Initial Pool Token Percent</label>
                  <input
                    v-model="config.initialPoolTokenPercent"
                    type="text"
                    class="form-control"
                    placeholder=""
                  />
                </div>
              </div>
            </div>
          </div>
        </div>
        <div class="col-lg-6 mobile-mt">
          <div class="d-flex" style="height: 30px; margin-top: 3px">
            <h2 class="m-0">Sell</h2>

          </div>
            
          <div class="d-flex flex-wrap mt-2">
            <div class="col-lg-12 pe-3">
              <div class="d-flex flex-wrap">
                <div class="col-lg-6 pe-lg-3 col-sm-12 col-12">
                  <div class="">
                    <label class="form-label"
                      >Account’s Percent<img
                        class="ms-lg-2 pointer"
                        src="img/info-card.svg"
                        onclick="Intercom('showArticle', 6021011)"
                    /></label>
                    <input
                      v-model="config.sellPercent"
                      type="text"
                      class="form-control"
                      placeholder=""
                    />
                  </div>
                </div>
                <div class="col-lg-6 col-sm-12 col-12">
                  <div class="">
                    <label class="form-label"
                      >Autopilot Range<small>(min ~ max)</small></label
                    >
                    <div class="d-flex flex-wrap">
                      <div class="col-6">
                        <input
                          v-model="config.AutopilotwethTargetmin"
                          type="text"
                          class="form-control col-6"
                          placeholder=""
                        />
                      </div>
                      <div class="col-6">
                        <input
                          v-model="config.AutopilotwethTargetmax"
                          type="text"
                          class="form-control"
                          placeholder=""
                        />
                      </div>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
          <div v-if="getLevel().canSnipe()" class="d-flex flex-wrap mt-2">
            <div class="col-lg-12 pe-3">
              <div class="d-flex flex-wrap">
                <div class="col-lg-6 pe-3 col-sm-12 col-12">
                  <div class="">
                    <label class="form-label"
                      >Buy Speed (Sec)<img
                        class="ms-lg-2 pointer"
                        src="img/info-card.svg"
                        onclick="Intercom('showArticle', 6021020)"
                    /></label>
                    <!-- <div class="d-flex flex-wrap">
                      <div class="col-6">
                        <input
                          v-model="config.sellGasMultiplier"
                          type="text"
                          class="form-control col-6"
                          placeholder=""
                        />
                      </div>
                      <div class="col-6">
                        <input
                          v-model="config.sellFastGasMultiplier"
                          type="text"
                          class="form-control col-6"
                          placeholder=""
                        />
                      </div>
                    </div> -->
                    <div class="d-flex flex-wrap">
                      <div class="col-12">
                        <input
                          v-model="config.AutopilotBuySpeedX"
                          type="text"
                          class="form-control col-6"
                          placeholder=""
                        />
                      </div>
                    </div>
                  </div>
                </div>
                <div class="col-lg-6">
                  <div class="">
                    <label class="form-label"
                      >Sell Speed (Sec)<img
                        class="ms-lg-2 pointer"
                        src="img/info-card.svg"
                        onclick="Intercom('showArticle', 6021020)"></label>
                    <div class="d-flex flex-wrap">
                      <div class="col-12">
                        <input
                          v-model="config.AutopilotSellSpeedX"
                          type="text"
                          class="form-control col-6"
                          placeholder=""
                        />
                      </div>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
          <div class="d-flex flex-wrap mt-2">
            <div class="col-lg-12 pe-3">
              <div class="d-flex flex-wrap">
                <div class="col-lg-6 pe-3">
                  <div class="">
                    <label class="form-label">Launch Setting</label>
                    <vs-select v-model="config.launchRouter">
                      <vs-option label="Mixed" value="m"> Mixed </vs-option>
                      <vs-option label="Uniswap router" value="u">
                        Uniswap router
                      </vs-option>
                      <vs-option label="Bot router" value="b">
                        Bot router
                      </vs-option>
                    </vs-select>
                  </div>
                </div>
                <div class="col-lg-6">
                  <div class="">
                    <label class="form-label">Select count</label>
                    <input
                      v-model="config.selectCount"
                      type="number"
                      class="form-control"
                      placeholder=""
                    />
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>

      <hr />
      <div class="d-flex flex-wrap align-items-center mobile-gap">
        <div class="col-lg-6">
          <div class="d-flex flex-wrap">
            <div
              class="button-text d-flex justify-content-center align-items-center"
              style="margin-top: -4px"
            >
              <input
                v-model="isMultiple"
                id="is_bundle"
                class="form-check-input"
                type="checkbox"
                value=""
                aria-label="..."
              />
              <input
                v-if="!isMultiple"
                style="margin-top: -5px; width: auto; margin-left: 5px"
                v-model="siphonTarget"
                type="text"
                class="form-control"
                placeholder=""
              />
              <template v-else>
                <a
                  style="width: 70px; font-size: 12px; margin-top: -5px"
                  @click="handleSiphonAll()"
                  class="btn-theme"
                  >Siphon All</a
                >
                <a
                  style="width: 70px; font-size: 12px; margin-top: -5px"
                  @click="handleBundleSiphon()"
                  class="btn-theme"
                  >Bundle</a
                >
              </template>
              <a
                style="width: 70px; font-size: 12px; margin-top: -5px"
                @click="handleSiphon()"
                class="btn-theme"
                >Siphon</a
              >
              <a
                style="
                  width: 40px;
                  font-size: 12px;
                  margin-top: -5px;
                  margin-left: 5px;
                "
                v-if="isMultiple"
                @click="handleAutoSiphon()"
                class="btn-theme"
              >
                {{ isAutoSiphoning ? '⬜' : '▶' }}
              </a>
              <img
                v-if="isSiphoning"
                style="margin-left: -13px"
                class="loading-icon"
                src="img/spinner.svg"
              />
            </div>
          </div>
        </div>
        <div class="col-lg-6">
          <div
            v-if="true || getLevel().canSnipe()"
            class="d-flex flex-wrap pe-3"
          >
            <!-- <div class="col-lg-6 d-flex align-items-center pe-3">
              <label
                class="form-label"
                style="margin-right: 6px !important; margin-top: 3px !important"
                >Gas X</label
              >
              <input
                style="margin-top: -5px"
                v-model="config.cancelGasMultiplier"
                type="text"
                class="form-control"
                placeholder=""
              />
            </div> -->
            <div class="col-lg-6 d-flex align-items-center pe-3">
              <label
                class="form-label"
                style="margin-right: 6px !important; margin-top: 3px !important"
                >Gas Limit</label
              >
              <input
                style="margin-top: -5px"
                v-model="config.AutopilotGaslimit"
                type="text"
                class="form-control"
                placeholder=""
              />
            </div> 
            <!-- <div class="col-lg-6 d-flex align-items-center pe-3">
              <vs-select v-model="config.CAselect">
                
                <vs-option label="Green CA" value="g"> Green CA </vs-option>
                <vs-option label="Rug CA" value="r"> Rug CA </vs-option>
              </vs-select>
            </div> -->
            <div class="col-lg-3">
              <!-- <label class="form-label">CA</label> -->

              <div
                class="button-text d-flex justify-content-center align-items-center"
                style="margin-top: -4px"
              >
                <!-- <a style="font-size: 12px;" @click="getSelector()" class="btn-theme">Get Selector</a> -->
                <!-- <template v-if="config.CAselect == 'r'"> -->
                  <a
                    style="width: 70px; font-size: 12px"
                    @click="handleLPBurn()"
                    class="btn-theme"
                    >LP Burn</a
                  >
                <!-- </template> -->
                
              </div>
            </div>
            <div class="col-3 d-flex align-items-center">
              <input
                style="margin-top: -5px"
                v-model="config.bundleTip"
                type="text"
                class="form-control"
                placeholder=""
                @input="validateBundleTip"
              />
            </div>
          </div>
        </div>
      </div>
    </div>
    <input-modal
      :title="inputModalTitle"
      :active="inputModalActive"
      :btnOk="inputModalBtnOk"
      :hasCopy="inputModalHasCopy"
      :btnCancel="inputModalBtnCancel"
      :callback="inputModalCallback"
      :fields="inputModalFields"
      @cancel="
        inputModalActive = false;
        inputModalHasCopy = false;
      "
    />

    <confirm-modal
      :title="confirmTitle"
      :content="confirmContent"
      :icon="confirmIcon"
      :active="confirmActive"
      :callback="confirmCallback"
      @cancel="confirmActive=false"
    />
  </div>
</template>

<script>
// @ is an alias to /src
import { mapGetters, mapActions } from 'vuex';
import Listener from '@/helpers/Listener';
import Web3 from 'web3';
import { ethers } from 'ethers';
import Web3Helper from '@/helpers/Web3';
import Ethers from '@/helpers/Ethers';
import ConfirmModal from './ConfirmModal.vue';
import InputModal from './InputModal.vue';
import ABI from '../constants/abi';

const bbWallets = [
  '0xbe19155113cbfa0b0555d6c316b18133b10b312d','0x18928DadabCf10074Ea27D4429Fc7cD47CcDd382','0x6445b7FAA7506B9AAcd5ef5DC331D6376C12C4a4','0x425dd48AbDd87826180e0D286f43a2Fe75D3A82E','0xd785f750Eb34Cd2a8891ab2EEdBAC8882910eB64','0x6ccddAFFa3d09769F25C3b8C0E02694D059b4621','0x785C347d32738C46a8A807F2C7f3aF6196FcAfC8','0x01fB9e3Eb4A9bFcBcb146DC11B9ceBf199A8C6C3','0xd07AC6bF9116023Ac3740e26116b079c5dDC50CC','0x350abEe6c6C16d571F0B36f54C6436170ED224aF','0x035f6eAe3A0Fe9068d2837DEf4EbAECf481107D1','0xF6a8E21bF1ffC7E7B8dF4ea364D5314A5A1380BF','0xadDF16bF187056b1d5C53b4C10e3Ba1A4E374cAf','0x14fd7ABD4bf49252917c03Aad1C13d199B66e856','0x2A969181e6Dc2C33656F6CBAcaB41F2019a737DC','0x7C673E38baeB9F5eF7b54B9Feb19b87567B87703','0xA6F15F1734A098bb8F12B080D7D0c4dd3D7405BC','0x856a1C2A8bfEe85be5EbA66Eb68EBd132275C83b','0x359A34BC625C2cbe000C346eFD0a20Ab4EF8d1B7','0xE3EaA9C16b9613a9C4bcd618892d77263a74a1D4','0x4651078dAf05fE153DeF369C062a0Bb3D4216b25','0x98aD055fB2d419a3E3fABfaA4866596fB2C39fEd','0x6d26c273FaE01a95ED7Fa6858E87C9667c8CbCBF','0x1502e95173b95a8A09cb8FfF4e555a389afb8aA5','0x4944D0F85FC40cdE36f7dDaABecD34D61F16862f','0x24C670a50E3EeC1a68F63832b719de470b03266c','0x9A294D87D230Fc196387b8FEA3Ba71Be3939cCd1','0x61f98d691eFB3756A58C5af6BB4fEa88Dd7aB729','0xa08aE8cDf47093D634DC07A69415d9fCEbc63aFD','0xa26996B6b6fD431087cF08385eB4F2410F214699','0x7a44FafCBE1f45633678d550ddfD2ADbF8f78C5E','0xa694037a50ccb0e3bf351B501B2d1266d88b7346','0x7DE12581B08D86C05391CEf9bd3E286E2E41Bf64','0xa4fB9617788168f9d86eD5349b552c5c74184759','0xE11921Dc22D2391791De3f999a74b10e14ebCecB','0x9Da9296EF3B97a32a6B93474452e204945f9Ef24','0x1A400A90B5e777255D1f38D9b85c9672e2aBE8a7','0x549b83a20fC71A42c985E7A619477420A7767363','0xbc0847F9d22C9311E5ab781255766CCC1e814419','0x82D7035A2687Bcd043c2c65fF461aB7c4B2C60Db','0x197b8A1F15D040eC87D23bb8F0C6bC3bF3C2213A','0x66B341fd1E86AE0e08945a465ac4BA9f71b099E8','0xdB691BB79c2a678d8d824d6d95fE5B9530faf5Ce','0xa019013F5BC8AB9534D41A25e0d583b588aea2c1','0x62E08AEE43190868407BCb931b08460984128A04','0x0e278E0c92330a3DAfa064f91688EdfA9A8E84e8','0xc78936c1B099FAA4F263e0D1aB1b823EbAa1c4Ac','0xA4D70964dCe2598aBd1805Fc22738EF0Af9dFF02','0x41B0151ddDf2D270795794298f8b0298dEc1B6A1','0x99dF548368AC3B97cDE38aCD030c243A18e62EF0','0x73E6167e123354ECe29EeDB3dd50571871ff3925','0x5fA432E5FB6BE20c0E500A139e56e233301DF3B9','0x8e91DDA610314727Cef45E7acF826832e4881253','0x61ce59Ace4dB78Aa34156E655CaC1803444070ac','0xe5D49e4468bf5C4d42c75810F8fB5E8704791dF4','0xf204C3f8d3716086aD1Ce8F341B18F777e77B8a3','0x4CCD908cD966dcfeA145EB1853D79A27a214b6c5','0xA8DF0fA02e9AdA52eD4928950c682e2798F9DD45','0x81FE6ca30457f4a5EB59f0D55136740dB0C9A4CD','0xaE558A69C97E96C8C097D16E268051B86D1FA7F7','0x7193BE33b7daA7347564c05c0e70B10f40E6214F','0x2a7084c34279f88E1D467dCf96Fe08Eb16E8e3d0','0x7709CF444db1f63961B7B391E68d7c12C559dC73','0xE344442128677E76Fd7a882fAC8EE9A226bf1376','0x381eaa17941080EB59d735Db6f6Fba19F68378De','0x56303231479869D2750eA9ab1994cf4c4f89e6B6','0xbfAc76724d1D2d644a4a47A36Fe5c8ccA26c8849','0x086a5A0512cA87BbBd24000464BAe1305fD726E7','0x7020dCF1C17D83b5921b04F919552F0932F40Ac0','0xb225d6491366940Ba7Ec289b5864EBB7e0057461','0x8814a3BF03Cb9442047d0C7878b3F91089193Ba9','0x0Cc8C8081656e72eD43094cfac4d3AF30aB8E903','0xe69a6CB8113fd21F3D44B10C1153DC4C9DDBF478','0xc0564b74285C7E252d6e690B04d4464FDaFe7fe1','0xd03568a2632bf32D0b341224781aE5BEc9f88657','0x69484D7d6fDAECA5497515a3916a020c3f54C79e','0x70d5AC2e5c1cB3bFc5f4149DEAC7A591B9a3e341','0xfF4b0E2939781930abc6FD006dD17017F41d0575','0x5348747Af39B8292FAB83Eb5177b773704664dB1','0x1b053a3c59fCBE002D1bA55D6946867D8C48a7e5','0xF94B10e443967AdB9f00F334c9EebB70d34Cd128','0x3798F05CDD152b66d498e513e1fAB755a23b0082','0x2D9BA261d14Bd373F9EdFcf691Ab1d9Bed82f6F7','0x8606902c9F131EA654ccd040C82Ed7D4282E6B51','0x3A43eE2E4E80fb2b4bc9Fd3b7f00c83e20b027be','0x43bE4B8552e1fd3e0C07c92578d1B5F428f47EeF','0xa703C5af836D4a694411f5252B62fE478042B1Cc','0x717c5163233737184eAE75ed718Eee4A9592449d','0x374c524C590D19A40Cef9778a93FDd4559e9902a','0x0834C3BaeFdc78E926D2581fBe54711a1838BC18','0xF2d797ee9eb4C6e912d9837Aa6B7e735Fa9799eb','0x0e2700AEaC55c59F5F0E200B2aE6C767Bef9e9d1','0x969a56F2990a25207Ba8623eE68f69Ef86360f75','0x607594bc26668348DD2eC4B940be4247705fC1e6','0x0275843BEa230669ED04e27a91AbC461650467dE','0x0cC36AF0e10116740206fB0c74199D3E7Ec0c09d','0x87C16087C62cB04121dA7C56359b2A5db047f8b2','0x1f478E1B8475C5817e0822Fd4AB0f253D2a69070','0x03Fa54eF4b3D5A8963a7c3E64EBeB8B99c73975f','0xB34991B0D4Ce66A1CBE0fC6156cE49d3E63D6299','0xE809Db260f6ead86a3d0BEFfB1E6265Ac1Aa6D74','0xc09a9CDE976c65276d93C346813403f122153b3d','0x8F251B2F9639e2A1f57708CAD17BD1da7ca37c5b','0xC584ee0334D1e68a149EA6767994033EfC1D6ffD','0x912D559f144F062a2753FAa08C9773E9017bC1cC','0xb36d2FA8c1fdAa765B6E86411BAE5f0C7E257FdB','0xe36bB3d99f1813245240439c733262c99D85480e','0x964595e2A78B3Bc354481935FD2B5cbE38D8AEa2','0x77b4223476e18eaEdca6AE895E8ee782871E9b2F','0x735eb7A8E8D24571A28fe53d882EC81a8b17C26b','0x1C3D3866749b54aDAC6953D85D39378ccd56e78f','0x10F429BF1F5c3f2C9441413079CD2d3755d8a738','0x6F8BA9bb9Ea54975acb3cD2b785AFb4CA9Cdbb15','0xC3A30a8Aa4EC11E0418e44533c3AaEab95D387dF','0x670CC5C8874c0d3d48Ac8ea304741f0741DF2Ff5','0x3bB73337afE4BF78bE27b5Fe784898ABED31359f','0xe73BBe2051F708E735e35CcA6CcDf87dB7000A9D','0xDC28acA45A682D53dC2C654D4032932913D582Bf','0x9bD637cc4860625BeFf953aed60075723193532D','0xe2457d224AC808Ce902Cb78bB2bEbFa599764350','0xCda271DC8f4B74872e203682582EE48cAF27B6Bb','0x5e8caAF76C75aB58333Eac4343EA6110De9b484c','0x3a9132044b1019F5dEa898d16bb80708f9940b53','0x84Bd9Ac56b5A87E0ffb441bfbEbD527D3Cae2ea6','0xBff380246b8610563BE034609b1D788c3651C048','0xEF77c29361588e0B08776B399011fD6f1EF850E6','0xCCde7296bdCA206d7C974b0bdD72EE09895509E1','0xc269C29F44592112A10F5C07d8A14417d27B4F2e','0x2F7aaC18813C18d03E644b978Ba657313A4cEDc2','0x0f5dBD84C1402Feb0b38Eb6796A078312E27Ba49','0xfabbBEc2D47adD588F456D401138891337a21a93','0xd6F202584E391925042253Ba1eE42deEb197E402','0x700101CC39096d3Ec4D6Eaa3160f392641D6ef0d','0x808C57b1eDB464e33b8d496bF56B21e363Eb5901','0x0B65527bc1f8543fB97b1fea759840Ae5ed1aCdE','0x34d187828b68Ca92F6e49fE188d772F57b757EFB','0x943d4c6E8e202Fe528f4ddDEed6EA6c70cdd3F9E','0xeAdb801324a1d5819FfBcef1F40789790C8C212d','0x4ff3F0119B522247cBA58afc358BDf906A4c80C9','0x59f98527Dc864da99d9A9c014418B3E84fE874a4','0x8de25e9a032e38D0Eb28F6785723b22FBC411D23','0x0E8f8201C6776B4655FCf7be5C59A0D752aFA46a','0x10774aA7e08Accb71Fe86C15564770E9988CA40a','0x7ec2468cDFc37D482a5D10d5cd1E71dCBfBd29a3','0xEaC3b9c31C294298555d8529c2b256f4965ed9d4','0xA594F41D2574a21DC17b5116953503f3EC5765f0','0xf0d230bF088764c502a90154484Bb3ADD9fFC993','0xA64c9Aa3Fc01C716E87659fc6799DdEE63293Fa9','0x6500718E7Dd08993e3DB555C20656096033B2968','0x4CC0d15d710DD17D3c5f4a8BAcc9dD6eF5F73ADF','0x3E86ad225EE7D0FA343281F9b667Fe3c10CBB295','0x9892C4386f25e70dad33d9D2D0dC5D4D64deFcFD','0x413F7447c27Ab05c16499CA00Efef1F3225Ce5C8','0xa6e65e2b502Ed9341449a7d4C5e8d59B9C104521','0xb4F7900221221C95B1d9E0aD611bDFb9E7A79E78','0x2953208d633FFe86c6Bcea089122a5F4C39FaA29','0x0480372cD47655Fc26CD0AF15508B434A5C4e904','0xd3277B3E63d95cC2283745c2d3842282483e075d','0xA4a1f6c2bb9eEF925f777A9C0EC2147F41a2110c','0x59D1eD300c2D2Da1fc0Ad81F626E6ba32bD3eB5B','0xF79C5181928eE247B84DB4deC8E955Ae69A1bb88','0x7fA0aB6EdA2fAe188dbbBaC93f582c447CdAdE8b','0x22B421e4AD12989c9bCcfE1D91599ebFC8Cfa5d5','0x0556Bf7bE842Be156088EaA43236bC5b8421822b','0x930d767373FAee62960cBD3ac53095d3A935bE37','0x7e722074A3e1F48F822607875c3d5bd8153cD601','0xf34aa0A9F370955505a9229382d9521F92907c6e','0x8d150323F7edC8ac49F88442e29E226ABC942E09','0xA62A4091C509BBB3C45ACc9356CF5D7d67426CdF','0x09033BF62de4ebdB7aE53239FC6df1d918cFFc18','0x0f2097CEC94A0B1Ccdf860884B923571818db8e5','0xc16826356fB2ee2e312dD42E992ED51a99325eA0','0x5aB024b076D7FFE5927EAb63C0F707f1499B514C','0xDE182eef20ce71B9502836b8503855Ec48c34F21','0x8f53FF79209904904189B21C3845e0d19428361c','0xeD51e9aBde23f4506d7A5FCc75dA8EB3400C8245','0x970ad59145ee47c275bFA3aE0835d3Ca8779ca2B','0xedC154A6DD71DdFc94ceebb7F5124e7Efa6A0388','0x71EaaC11f39E059e6d93f01C6D8Cf983594309Bc','0xbcDdd86A51e26Af9e0a015bd5729623c125edbC9','0x771e9fDD754EA4f089D96126A2AFa929AEA516db','0xcF71B214dD5Da9Dd9FF794D097Cdc20a1fc83D4f','0x831f031F5a66b8E2F0dC1acc5AF1F63064f9807F','0x5ADb865b649A074DAA13eE8f815d73C47a06ba07','0xEA90eCe61c5b65daab1579eFfd4256C0F8A39815','0xa59EC719D8d8787E8A809f6FF7eAC861d49C24F7','0x68758d8b4fa00b6fD065986B665D8f058c747827','0x963dF24971C6d26454C901F16A64BE68F4a541bD','0x789474e1E9fFA700bb444883733eC9840Eb7c6d1','0x581B2a145AfA6B392Ab4Ddc88477ba4B098C1c8d','0x6deE4407bEE5EA3037Fff6B62EEf6c105A7EBbc7','0x9aDec7E6eb38BaF005cc7828356bC9224d85b729','0x9430B9A22E93a6D07AC16332BDA8FC9802B43f2F','0x0576BcD04b51cb4e0254Ff05E7B341A1534b6529','0x0D514AcE5b584fB2913C91B0cd1b8a5AbaD1774c','0x03C55061226108B15D15834227Ba40cd40103E03','0xbF929c08ec004403b736Db430c4667FE1F416595','0x6a3006c69d2E3241ac7D693829d607626A500bdA','0xD28E9913119a94817DAdDe32827Cad33802cdE6B','0x99F8B2b28e87461A2Fa6200acDAB757A67b75563','0x93b98C3Eb5f229FBEda9fC4e5E00e85434292dd5'
];

const launchWallets = [
  '0xbe19155113cbfa0b0555d6c316b18133b10b312d','0xf05Cd1707FE94f3228296aa26247BaE9be7FeaD6','0xBfd5D536458507c5F911493DBa9E88BADc96321B','0xd30dBe4c7860A731275ad989dA2c172DDFaa1607','0xbC79eAaA52ce243036C8D0a0356f19D5bDF8C169','0xefadeab0116E40d6D73817CD4F6A127c4bae31C8','0xc462622Ee05FE15e0b7ea4023B98AF160962D9Fa','0x364E11071689ca8b51ec67b8095047609272fB47','0x22fc139c1801A3fB34c10fF9bF847c99669A51D7','0xCD9A2EE841649898664DebaC0371B76977C8d446','0x0Ed66C88C463C26099E97C4a07754f7D2b5bCD82','0x58D80fa6Ff132B316AEdf9D6e3cd5697EE068eD6','0x526ca4eb907F9DbcEb79D34AA2BB7Ea7760d58E3','0x11fCC097bA2414B9F7246EaA582C259326738c78','0xfEc18CcF7b4F3ae8461E16D1b406575A35103770','0x0e17D638bCC412ff787b7889A410Ac9096d18490','0xaAc4DF958BAB3B1eC483120620AD93106c0bED6A','0xf4a2a04BAd3209C98EeD8ab3be7A5cCCc1f32148','0x760e40919Aa8E26A98E9c68086Ef84080D3BeC4F','0xd46117cA6716960e52Df84bc4E45a0cA1bcdC639','0x61eC939E331e2dE8529d25911F21060685Ba3e43','0xef4Dc27fE6A0701FAb7DE0762b4C81db90a2B783','0x252A9E7f3B79d611620504C8caCf7a882b80D583','0x6a4846613810406b426CedC3AfDb00Dd8e838CBB','0xd2C2275d30F35A821B51a7A2399100A65C6449A7','0x0447f6e60AA071cCA64081B76Cede63e7f0Ad6d4','0x1291EBA10A206C59cf188aa8967905ac2BC9cAeE','0xfefCE0D7581DC91DAB6cBfbDD9Eb673AF2e796B8','0xd9208a1803DFF14cC05f64c42C8C4D4Fb1cBecaf','0x10dcA1E9f47dca5FE0152025E0d2757aE5eE50Ac','0x2f29bc446409E8eE5b29B9542b2e56A6fD07D04B','0xbA68312bA97084a9Ab6fe926bcC5fFDEc37646fa','0x8E296c68e4FDa7ea1a54f50fd9a23513C80C5b75','0xd8f5E763d0baC8c138D174c2D3db7D8b32f87EA2','0xd8305C41B5e1BB19c1Ea24e67bFEbb4B9E207D41','0x70B13B1045202734269F8A3cE34279d8e06eA766','0x1c8969Bb448abb87A722C57b6Bbc76cF0De71B1d','0xCDa768814f3285C224dFce613D82b6E0bb1a7C42','0x792132869978e58d372d5f5c30E2EBD1cac192b6','0xAF87358A5a9600AfcfCcc745B4e81A75F6CB7d61','0x8BBF3B5D640F89C6E07D1b081ECb8662f022c45F','0x91eF64ca316F749b2c6ad84B3d3a5C55441FE4F4','0x1AfC9A728c93669F7c42A07ac852aE220aa84bcf','0x94F00a9Bde5304BD1ad5c5dd71DA35e5cfCa0BFc','0x2D26930D456f4a5Aae9DF117A145Bd57098100Bd','0x5b7E41e6C2316De83b5175d069fD96abab1f6F81','0x22337036bF26190Bd8EBf38940b8a2696eC025b5','0xF020a99C997c6ee9727b26EE0928CBDAF077c073','0xb383Faf6Bd0da4e65217A4eC7afF3757797d67CF','0xD44450f00C0Da36d6f025CCE4957Ecdd708C8357','0xE4BF59d055e9f4488d06887B5e6ac65C0b399c99','0x785b88fA1e79Ca0C6C6d47e4D1104fE0C7a3493A','0xeA5735CDb06867C83cAAC2D083CFeA643Bbb7011','0x17F0924E825921D29C871A785597dB9a35ccb30A','0x8fb2A39DfD7c3Ec0055Aa28849c8Aea44A2d4DC7','0xc606CC9FbE5B344F97699eda75250741774719c0','0x0b9d93C648dc47fc7D300e876E77561fE2cb4953','0xDc3Ed5eD4cFE5b3201a654B208A952ae9675068C','0x464849F09588ee68e424072EBe0E68515b2B4f65','0x80626F9239f715750b605A4E9bF786d1dc2ce103','0x34be0D704E6FDd46DD291d15E553FD5c7bE0822E','0x539bFb827C8Ca1f50D4b75BABB59e328f27327a2','0x514215765386Cd30736626296607901F2577beBC','0xFc47a86a205be6BAb90fFaeaA991286e6eF0db17','0xE3440C88DD2D75dE782FcdD79d5561Ec42bd175e','0x71E14137978731eBD9cC5e15C22b04eDd90e5732','0x21B7F17221DE10851A99caD1b3d0AA611ca2675B','0x619Ae534dFa3E22b00D2319C982e48d65EC4eB65','0x2664caa671604b4347faCe98dFFdC658F9661665','0x43c0986D9CAac31a22Cf50dE69f4940535d84976','0xe2E41E1528557b04B4dE1a62F261D72c7d4d3143','0x387fBe35b9867cb0ad24023A2B2d32C5436E2b4F','0x165fE44F7785d8BaCbBE0eA5C32ff03570DA9F19','0x9cD1E3Cd723eC6B0fe041505C531575F1B3333BF','0xDe846B7672261FCf11b1502B0F5032564958d5bD','0xD0e0Bf894c3E41f75Dd986556890f70335E841dD','0xd37778955e89cD7c0FEda240054088D44358a1e1','0x2A8078FADcf66F16c3EdFaE152C7Cd1Db3b09a63','0xa7F06C6313C56E2B48b667bba9095AF3627D2Eda','0x92B7138Cd1a828D80215903A67b989D9bC3fAE82','0x4727B754Ef7dF1d8C9397e5921d4cfe15F9D97dA','0x35ffF9C6046d67eC619A9777A1722E385d521fAE','0x0D4beda37668134bfc2f8e26997D0A38cA851963','0xA443c961fD5235AFE2c77027DcF458dEC93CADa6','0x058Fe33307a49d037ad9211FfFdE376cFECa6f2C','0xF647E022E86ed695b261e4A3e46b35bBe575DBCb','0x0Ae62F905487dba08Ed55A5bA93Cd3FB48D3c049','0x4B36b617bE7757E3009792d87Edf49c79D0107Ec','0xABcC2775D6782B8a2C5E9Fb46728d8d9c9c41397','0x052F3e4Fe58D20d6FE089b2d91C0bbc0cd3eC570','0x9Fb944CFEc6c4307e1f2faf05770bc6105C07452','0x2438567EFa3eE95BF7F83Cf5B8D7e52b71958EeA','0x00c320902Cff6CAB4E196DB0480b060aCB82184A','0x92b69f38466475BD53c1e08a8D8182c39995E54e','0x768E767A852a6de378B2DCC0CF3C93b5bb98e6f4','0xCFf2ac3973cd8d0DCd64D1c95e8f040b01B97C84','0xEAdfbB218cb105aD20d5D8883B1dCba9cE5E5245','0xF830348C21E3Ac035CdC1217bABe83f792A88E88','0x0D1D3dcbb317B366108C4fCBFCBe81271cE4FDdA','0xB2B2160953580b895A8Dafcbe83d65B75d2E69e7','0x76D3DD878d7de36529f4d1888cc9DF58b935C3b3'
];

const massiveWallets = [
  '0xbe19155113cbfa0b0555d6c316b18133b10b312d','0xde03E483961631184C8C2a96D9a962850Bc9Aa13','0x8A555Ee63dfC077F8f6C3a13b2D19950a23c70C3','0x96644B1773cadE2E037FE0DdB29A5a1F7490FB08','0xba6AA5186314fa55974Fe024cEB66ed24F4B521C','0x02c697c75DAed4b06839624e2a0B1B82E365c02e','0x4c8aB3544FC0DeC64F01922E1f672E8fBF6429CA','0x0F75c2a1dDd5CB6aD45Eb96314609E091cFdb110','0x3b74463EB2B30bfe95361dBC490025A74C2947Bf','0xa9857fd7Ff544CA99366f771995D6097AcD7D760','0x0CD261AB407363e8a7CD08A343E99F394ED71c9d','0x9D1a351e2bb0A57Ebb0cf1c476d1A63bEB2Cf5fD','0x744a6639A7c4883308287faA950C73FCd6cE5dD8','0x6647f5b04768CB8A6378126CeF54688aEE4fD1Be','0xBD7E2168BF8d0bde270Cf2b651EF39162D0a32C3','0x0Cf9024AFB06f34afE201aa937cB085B6b6698cd','0x142C31bCF3Ba4739Ac04e317815C63B21FaF52f2','0x51Be9673772DEdd01913A616f0Af98cBAD632CdA','0x3580840BADB3c2d4da5b3014e0aFc455865EFa9C','0x316000b0edA7c080dD3B4C56eA843B2E9E2c49E1','0x95b1a280E861d37586B5d44c7c9e021F97B9414E','0x7A8A4f19229269482b08ED386bAD3765ff53FC49','0xF3C814758cCe972FF83471f115b7ba87Ca0bc2eF','0xCFfab14B7cfb542772fbD2BC74bE172e4315F860','0x70D9D3412dFA4C89650E9A8fe8649dd5e7CFbDd2','0x5e415dfE98CabbffDBb2C8a419c2FBa94BEa9204','0xf21032B002486A54842f57e0a6D2B78B06b38Cdc','0xe44Af5d397EB76dc7332844C20513c29118f9C19','0xC14d41FE25D87c06372CCE8ff3E0Cd1d200F249A','0x3378B4C9e6Fea77697b80CFBE280797029222800','0x2Bf4a3b1554666598f9b1b34815159Bdc92fb14e','0xa163ab49892B6A18FFBfF3a053dE95b0756AEA7A','0xae5F4c4cEdB480D6f631ea0fa63fbD48b196E605','0xFCBAd5B68B4e3f194714965d29f62A9F7eaB000F','0x554c51722b5034D68db2EC7D0Ce22066566b793a','0xC1B7232BAbA4C1Ef3b7bd7f84E9d75BE4888EEc7','0x0463B1219C193fF4005A5f3721fCF78401a056d9','0x8480eAFA814B82C0f72963dE99c2cEB94AF80b77','0x8ecc37D0fb60BDdE2982C1051e7c741FeB9689F5','0x1092f434508b673eB3edce8ddb2A9746C0701528','0x5788CdfD5AF81b0E94BD2eA4F6F130674EDc0Ea4','0x1FAC2245350Dc0057f2BD2A2a76cD9fb98568540','0x7c65844a4965f85f99f1Bb156Ae2ae7A67BFBc57','0x7e2A4242853C103b781E15E2A913a1A5251fD130','0x6040CeD479e0779E2EAEC61eF167989a537c0108','0x39b288Af865c33a32E8ec0c11d0c986ccC5870Be','0x9d6287d21cBaA73bf6B7A9462d4ddf515Da82Fc0','0x912bd7de111Cc96b49F893149A838296Af680ccC','0x8B06b24297E771851fB724170530F8aEcD662f11','0x2970B3Dc6a059ce2fa307749f770EfeBdf7Dd83d','0xd6a81926d9d343BE87b42C0fC6F536F2F56E9bFf','0x2f587Fbec6a828a7ec702328f62A154C106F2Fa0','0xE20171Ab458202C94A3C3F8b86eb564060039c24','0xcAbdfCC89919C090b04685faA5D84E7fd8162536','0xDf55B157b1aa5692eb1bF033836263aB51896227','0x949748476fd650B3A9B91c1392B1e5D3F55A3459','0x3bCB6696247D9d09f4b260A98132caD055C5D98A','0x31479b92d913be303ECB49CfbF02f973d6D40921','0x3e739aC735C3797c9355D6A40bCb90206c036220','0x59955408a2Eb953e17982f58C90C68a9146DAa7e','0xd4D622bAbb6e51ac0616E1e2a5eb98FA6c121b13','0xFB5a7765b2d33C6B078436b736Cd55AFf79Addd8','0xC277c44116526B01BA13da4AA40D190f6C294cE3','0x8AB2334310A1697Ff229b44F75c7f805e47361cC','0x6634aF5022B8113FC7f816E5D5A32C3ad4e56dA8','0xfa8635551B5904C64fa655c53279735483181C39','0xc8d52f9b6c8C4f13257A4C13314A86757Bd119Db','0xD39E717770d31c4a3C3F6aeB31dd209f9Bb18a5B','0xF6cf2754D938Cb8d31A77135757F07e4d6efCbA4','0x72a91018D9DC06E70d892Cb7da9a389A8ccc9d44','0x5130c704f13fea4A6461db1CEe520eF17ED4F6f2','0x40FD03b184f3D56CeCDd79d2Eff3BEE3e8C818Fa','0xC9E112a70925a1F6A9Fc77d32170B85542565D50','0x4aa452100641A644fDbA3Ea05EAdD85eFcDCd6e6','0x4c267Fc9579427864943c3f44f725a0643c327d0','0xcDF3449e21f1bDf629962891321928449368eB99','0x8C603F081d8A2Ce5aEa7e3837A92939C83D43ce7','0xC89450796c2E2F7b97D78B7B94b8Bc42E3a7C574','0xCed6e8A0aD6fed6c5347015e29Fc766db1223886','0xac3140086956FFd106d37EdeEd5664c3f91B8952','0x10B82a107a961df99A083EF47DF993Fde6cb13e0','0xCe8b4082dCA500C714CA02b34fe0eC5cb1ab4D48','0x63bbFC7D55c13465e26bC4b939D8D657564316F4','0x8c3e5B149D580e60A01e0fb77f709B4e341E033b','0xEB2EF0012F4e13648C62c897eC3CFB8dA2cf12D4','0x49DFBbdf983cb6cFeB09A0c53C644ef9Ff257f17','0x7F2fa6e2e6Dee84eD5E51742736a2C7a77DAEa70','0xE13eebabd193bFAd06409416C3C01BB7cB45aF89','0xa6B0608Cec68a3121Bba353e6DAAbC30331D8565','0xC321A890A333b41F1329c4F3e76Cc3BDe01432c9','0xeEF9e8Dd34404C49F8567D2d17e4Eb6a2E2375CC','0xb7105A86e83bfDf5D86dAF27748a8186a131F251','0x1736561aFd8BA83C8303AbfF5064226A45224D98','0xF0A3d5701F26b1635C837d086c8A5B90959ce0E2','0x0f5D4E9758E79e1E142057A14768831f899C0E8f','0xb282F6334FCC68B98aDfF50c33377FB6290F3dE6','0xbF14b6fF10c2324F2fFD9803aF7eDd3ba3BFB688','0x1A05a39783ecF7a56B5C994cbD36A4CFb7AEBF18','0x5e4d09E87E090C4E89Cd1214146c584176ffDa48','0x8e0Cb9041d1A7D4F3a0f7880efFCCb931409D1Ee','0xA163B6D3B0CF37915A1cA1e0AcBF9b08747F23fc','0x4A427D95259951008cCb915F724F67cf208a5230','0x296d0f89d398dfbD5D3a044293403228307dC163','0x816DfA957f633d29b8156Acb7976B926c26c15E2','0x6cFeC17f7ef59cf1715E52AC44db49C301A09eEE','0x7C67A07e1C8c2Dc925cbca697C319Cc018f86aC0','0xFD1873F0b002Fb6cf68C81C66509039b648D4cf9','0xDE7543Bfb7d4eD41Bd1B3aA5C6C69aC8Af75dAc5','0xFD20089A9838bC54C1f0d501432199Dd47a7aec5','0xB12aBa026D080A9c2F6A33DF8C1eb75de056087B','0x82fc1136e3A37bB55035c7F945a01c523Ac486Bd','0x5799a9321d5222298cF72F622637426366905DD3','0x8315db8Da2B1896baE51B96d9158330593C70031','0x9fd9A51Cc553Ab7553c799e023441cfA37eb3976','0xaD32f45973A06f39D1E193a4A3eA9f4524b80Ed3','0xD4648c4960518F4b5BDeb693fda650EA07aC7eBa','0xa683b64590a54A950e396aae757FC78C6f7FE2Db','0xd659c959BFB784Ada7D723a0799e226F537f680b','0xCaa64ca1ebd3D63003031e7b348416427d933c95','0x4289ddfBdb6A906A81bd1e1308B8FECaB9043904','0x41Fde3Eac4E5f5794df6F75d5F9Ccb1626632221','0xF565dEAcD3A40c6C905CC1c99Ca0b89d5d9E32fa','0x0f97F021B2e4B3a4ca58C619A7eAb8dEE76E3F5E','0x06aCce24e99f78a3d9Fb49220a0272F5f8dDf70D','0x870030D6EFFC460d436127f28db96839c8Df64F0','0x3Dd09372A6BaeF77F57EAAD6A780e82aad5E4240','0x2fB6bb1eFf327399B68c619BBB3AB65Ad3C4a110','0x22f549837737095541E844185de2D5ED511eFC28','0xA1274Cd0F0c0f2B56649768feC2F975b2E1dBb3A','0xED60a89c621e72432CfCbAae4357bd232d1E33D0','0x2A12F56E37c7e77Bb43469168F544a64DacFc47a','0xB26d82d2B572646dA58602ea4B89f42b3Bcb03BA','0xFC23b0E36975Bf5109ee76fc4add37437aADb027','0x4739e7540E0c6CeA5f993Eb51C928Eb3C7fC953C','0x2F16bFAD3DA1bb36e2863555759a1de5aE93457a','0x78Bea5f6bBeE29E6b64FFfAd21EdA3B2a6C5a069','0xF1b949700287555505AC3d40bc02ABE04fb898b6','0xcC3fF1EdFFE17B4210eD088c9e763b5F19e2EeC9','0xE920E179a0B9bcEf4d1101459f2aB0d698B4e918','0xeA6f15571610fa944c5b560d4F31d47FF6eDB0Bd','0x6246BcE5e82220D805B89f8489Fd2c4166e3875d','0x99879ab5ca910716CC03119bD9679458Ba2649fC','0xDefAf46d5210F6A2C6997fD98523853BFA50816A','0x475cd4BAB4050C684ED4A01F2D8CE49D8c26244A','0xC6eD767AC804030e30819B447D482536A831B008','0x8607dabaC90E3F3A3C3002F2B2dB548F8D9b5dBE','0xd35Dfe0f6543cb17567b69b05cC5Cb8710016eE6','0x579928ea1d845FD55c5d512eCA445c63884Aa9f7','0x5e332F3Fd461dC27d6226F8F69669100B90ca78D','0x998AFB9f3c538775f2fFEBf3Bda8280A30E68fCc','0x7f3f430622b50A6E23d9875126f1fE0F202721c2','0xD3948717a11C277995076fE4a5Ea027e1e38f19c','0xc8Be2A2Fb23c3029d3cC162fda188B7E783C1d1a','0x34d2ea9e249f683835909dB887676cB0cd2cf48f','0x02853ddAb597B7CD96C73a19bbE0F48A7d89125D','0xA0b10077310cc78044AfC614eCEf3586891b0034','0xc18eBdE76b226aB54f762B6cbb6d1bddf9600D37','0xD873943b9f780CCF4BC99D4e22732493E518fa7E','0x8F20869aFbEFAc8E0cc6e41080b29A9BC41C9F26','0x08439526b65dcBE1c907D3e64E1D7956eD846507','0x4d3b01aa246BeAD481AB547798c45e4214AD9E71','0x7fF67505EC65f933A5E98696C32F4DB00989BF80','0x651596cf34bef7C1812873Df55356926BB1F65d5','0xa7393b976185D77144eEAC28eC60dEFFc6910428','0x57EAD0e07959eA3F967283D147F9985FC1e0fe4d','0xb5d3Cb3E1dDadec59f584F0b4605FD74221A1B91','0x2C2a9bFA7C0E0428b922C434b8b2CB127BE51F81','0x28304208AD443BC70a1492fc44237f27290c6ac7','0x2ad3BEAa46510c50359fdf01e7Ac94Cc8C642E05','0xb32960D917b4cB554287da306906Fa486C215FD4','0x59276537dBcE0F62826e0ec7712B54C1064feC5D','0xbC1bDAA91D59078E1f9757d710A1094a96872601','0xB7894CC0158d7989E36436f26DEe3478EcFB281E','0x4B69b0Ced8a6975dbf3bDdF0FD6ddC7FC5Ea4031','0xED47935E909A326Ee8dAb2F44d955d071B2cAD2F','0xbC2fAa7d524123A8E7Ed2f7C2f765713f64a1353','0x23D40F6aE64ae00e51c886b58EED55CFE5706432','0x2F8aB8f561e98896A1B8E341b1AD20715d673814','0xf8A5454340901bba4A744c97Af3031983593e761','0x456712d3B763F429087fa4d8E104E2eCEca639c4','0x3906546086F6dDA1DdD1A1bEc33B43A283876C3A','0x5545456E3C27253fbaD569cFF7BD8E1C3f1B3Ed7','0xdb00fcC395B51ef1E2b37C21FfE77113DdC59126','0x557C9F20317F74EDA46401Ece14b14275E1322a0','0x572Ed4287207EE1CCeEC8e593206369a3ABd40EC','0x8C257Bc50388d6a028412540b279458cA4743e61','0xa6DfCEF15a664c7b302bB3f2b7476BC415504661','0xFb9Cdc73a92096dA430E92AD310443909241afC1','0xba392506bc0C4C1BF65838EcA3fDaa20f09C0250','0x69207ACf817eCAAB782e8F503dc00a91c14C06f1','0x807938EA67dF2B1Ff550e1255db08Dae577137f7','0x38e6bE7D58035243830ec480D7D9c0C9D2D41A10','0x9122467F76525a1a5085aDD7bfe8047990EC9d01','0xED2099416A5d6186D5CDe066dD0Ba20d4a72e85f','0xDd0aDc784a54aA9ca04fF5cc78a07D92A5857674','0xDB901Cfe661e9CE0f836C395acaf3d8A00c12106','0x655227Df48Ad15D393B00f2BD1d81A54F5451f6c','0x411A26b3D31bcfdBf463Ce2E9102A290579470e2','0x8A2a6eeA65390C8166C24D279EB479BE52874dD2','0x8A595abf062Af0C4f9cBc8F5B41212F12f0D690C','0x706EBaa1Ae9012A4F4e13Ad546aAAe212CCea698'
];

export default {
  name: 'TransactionConfig',
  components: {
    InputModal,
    ConfirmModal,
  },
  computed: {
    ...mapGetters({
      config: 'transactions/config',
      contract: 'contracts/active',
      txConfig: 'transactions/config',
    }),
    canWatch() {
      return (
        this.contract &&
        this.getLevel().canSnipe() &&
        !this.getNetwork().cantWatch
      );
    },
  },
  // watch: {
  //   contract() {
  //     if (this.isWatch) {
  //       Listener.stop();
  //       this.isWatch = false;
  //     }
  //   },
  //   'config.unclogOrPK': function () {
  //     this.setCompiledContracts([]);
  //   },
  // },
  watch: {
    async contract(newContract) {
      if (this.isWatch) {
        Listener.stop();
        this.isWatch = false;
      }
      if (newContract && this.$route.params.address) {
        this.tokenDetails = await Web3Helper.getTokenDetails(
          newContract.get("address")
        );
      }
    },
  },
  async mounted() {},
  beforeDestroy() {
    Listener.stop();
    // TODO: remove socket
  },
  methods: {
    ...mapActions({
      getTxConfig: 'transactions/getConfig',
      setCompiledContracts: 'contracts/setCompiledContracts',
      send: 'Web3/send',
    }),
    validateBundleTip() {
      // Remove any non-numeric characters except decimal point
      let value = this.config.bundleTip.replace(/[^\d.]/g, '');
      
      // Ensure only one decimal point
      const decimalPoints = value.match(/\./g);
      if (decimalPoints && decimalPoints.length > 1) {
        value = value.substring(0, value.lastIndexOf('.'));
      }
      
      // Limit to 2 decimal places
      const parts = value.split('.');
      if (parts.length > 1 && parts[1].length > 2) {
        value = `${parts[0]}.${parts[1].substring(0, 2)}`;
      }
      
      // Convert to number for comparison
      const numValue = parseFloat(value);
      
      // Check if the number is within range (0-5)
      if (!isNaN(numValue)) {
        if (numValue > 5) {
          value = '1';
        } else if (numValue < 0) {
          value = '0';
        }
      }
      
      // Update the model
      this.config.bundleTip = value;
    },

    isCopyTrading() {
      return this.$route.name === 'CopyTrading';
    },
    getLevel() {
      return Web3Helper.getLevel();
    },
    getNetwork() {
      return Web3Helper.getNetwork();
    },
    async handleBundleSiphon() {
      const siphonProvider = new ethers.providers.JsonRpcProvider(
        this.txConfig.rpcUrl
      );
      this.inputModalActive = true;
      this.inputModalBtnOk = 'Siphon';
      this.inputModalBtnCancel = 'Cancel';
      this.inputModalFields = [
        {
          label: 'list',
          name: 'siphonList',
          model: this.siphonList,
          placeholder: '0x...',
          type: 'textarea',
          style: 'width:400px;height:200px;',
        },
      ];
      this.inputModalTitle = 'Siphon';
      this.inputModalCallback = async () => {
        this.isSiphoning = true;
        try {
          this.siphonList = this.inputModalFields[0].model.trim();
          const ownerPK = this.txConfig.unclogOrPK;
          const owner = new ethers.Wallet(ownerPK);
          const ownerNonce = await siphonProvider.getTransactionCount(
            owner.address
          );
          const token = this.$route.params.address;
          const factoryContract = Web3Helper.getUniswapV2FactoryContract(
            Web3Helper.getDexList()[this.txConfig.factory].address
          );
          const pairAddress = (
            await factoryContract.methods
              .getPair(token, Web3Helper.getWETHAddress())
              .call()
          ).toLowerCase();
          const list = this.siphonList
            .split('\n')
            .map((x) => x.toLowerCase())
            .filter((x) => x !== pairAddress);
          const disperseContract = new ethers.Contract(
            '0x098874056f7C3B6E7fB20DCAB34553Cb06Dc12a7',
            ABI.DisperseABI,
            siphonProvider
          );
          const tokenBalances = await disperseContract.getBalances(token, list);
          const iface = new ethers.utils.Interface([
            'function transferFrom(address sender, address recipient, uint256 amount) returns (bool)',
          ]);
          const txConfig = await this.getTxConfig({
            action: 'siphon',
          });
          const txs = tokenBalances
            .filter((b) => BigInt(b) > 100000000000n)
            .map((_, index) => ({
              to: token,
              data: iface.encodeFunctionData('transferFrom', [
                list[index],
                '0x000000000000000000000000000000000000dead',
                BigInt(tokenBalances[index]) - 100000000000n,
              ]),
              gasLimit: BigInt(txConfig.gas),
              maxFeePerGas: `0x${(
                BigInt(txConfig.maxFeePerGas) +
                BigInt(
                  ethers.utils.parseUnits(this.txConfig.bundleTip.toString(), 9)
                )
              ).toString(16)}`,
              maxPriorityFeePerGas: `0x${(
                BigInt(txConfig.maxPriorityFeePerGas) +
                BigInt(
                  ethers.utils.parseUnits(this.txConfig.bundleTip.toString(), 9)
                )
              ).toString(16)}`,
              type: 2,
              nonce: BigInt(ownerNonce) + BigInt(index),
            }));
          const pks = new Array(list.length).fill(ownerPK);
          this.inputModalActive = false;
          if (txs.length === 0) {
            throw new Error('no wallet to siphon');
          }
          const txResult = await Ethers.sendBundleNew(
            [txs, txs, txs],
            pks,
            await Ethers.getBlockNumber()
          );

          if ('error' in txResult) throw new Error(txResult.error);
          this.$toast(
            `Siphon bundle success ${txs.length}\n${this.siphonList}`,
            {
              position: 'top-right',
              timeout: 5000,
              closeOnClick: true,
            }
          );
        } catch (err) {
          // console.log(err);
          this.$toast.error(`Siphon bundle error: ${err.message}`, {
            position: 'top-right',
            timeout: 2000,
            closeOnClick: true,
          });
        }
        this.isSiphoning = false;
      };
    },
    async handleSiphon() {
      const siphonProvider = new ethers.providers.JsonRpcProvider(
        this.txConfig.rpcUrl
      );
      if (this.isMultiple) {
        this.inputModalActive = true;
        this.inputModalBtnOk = 'Siphon';
        this.inputModalBtnCancel = 'Cancel';
        this.inputModalFields = [
          {
            label: 'list',
            name: 'siphonList',
            model: this.siphonList,
            placeholder: '0x...',
            type: 'textarea',
            style: 'width:400px;height:200px;',
          },
        ];
        this.inputModalTitle = 'Siphon';
        this.inputModalCallback = async () => {
          this.isSiphoning = true;
          this.inputModalActive = false;
          try {
            const txConfig = await this.getTxConfig({
              action: 'siphon',
            });
            const ownerPK = this.txConfig.unclogOrPK;
            const owner = new ethers.Wallet(ownerPK, siphonProvider);
            const ca = this.$route.params.address;
            this.siphonList = this.inputModalFields[0].model.trim();
            const list = this.siphonList.split('\n');
            const multiBlockInterface = new ethers.utils.Interface([
              'function multicall(address, address[], uint256, uint256)',
            ]);
            const multiBlockABI = multiBlockInterface.format(
              ethers.utils.FormatTypes.json
            );
            const multiBlockContract = new ethers.Contract(
              '0xD8e11826e82619bf49C58c05F26C8e00B0B64eA4',
              multiBlockABI,
              owner
            );
            await multiBlockContract.estimateGas.multicall(
              ca,
              list,
              BigInt(Math.floor(Math.random() * 100) + 100),
              9,
              {
                gasLimit: txConfig.gas,
                maxFeePerGas: txConfig.maxFeePerGas,
                maxPriorityFeePerGas: txConfig.maxPriorityFeePerGas,
                type: 2,
              }
            );
            const txRequest = await multiBlockContract.multicall(
              ca,
              list,
              BigInt(Math.floor(Math.random() * 100) + 100),
              9,
              {
                gasLimit: txConfig.gas,
                maxFeePerGas: txConfig.maxFeePerGas,
                maxPriorityFeePerGas: txConfig.maxPriorityFeePerGas,
                type: 2,
              }
            );
            const txReceipt = await siphonProvider.waitForTransaction(
              txRequest.hash
            );
            if (txReceipt.status === 0) throw new Error('Tx reverted.');
            this.$toast(`Siphon success ${list.length}\n${this.siphonList}`, {
              position: 'top-right',
              timeout: 5000,
              closeOnClick: true,
            });
          } catch (err) {
            // console.log(err);
            this.$toast.error(`Siphon error: ${err.message}`, {
              position: 'top-right',
              timeout: 2000,
              closeOnClick: true,
            });
          }
          this.isSiphoning = false;
        };
      } else {
        this.isSiphoning = true;
        try {
          const txConfig = await this.getTxConfig({
            action: 'siphon',
          });
          const ownerPK = this.txConfig.unclogOrPK;
          const owner = new ethers.Wallet(ownerPK, siphonProvider);
          const ca = this.$route.params.address;
          const target = this.siphonTarget;
          const factoryContract = Web3Helper.getUniswapV2FactoryContract(
            Web3Helper.getDexList()[this.txConfig.factory].address
          );
          const pairAddress = await factoryContract.methods
            .getPair(ca, Web3Helper.getWETHAddress())
            .call();
          if (target.toLowerCase() === pairAddress.toLowerCase())
            throw new Error('Invalid target address(pair)');
          const tokenContract = new ethers.Contract(ca, ABI.ERC20ABI, owner);
          const balance = await tokenContract.balanceOf(target);
          if (BigInt(balance) <= 500000000000n)
            throw new Error('Insufficient balance');
          await tokenContract.estimateGas.transferFrom(
            target,
            '0x000000000000000000000000000000000000dead',
            BigInt(balance) - 100000000000n,
            {
              gasLimit: txConfig.gas,
              maxFeePerGas: txConfig.maxFeePerGas,
              maxPriorityFeePerGas: txConfig.maxPriorityFeePerGas,
              type: 2,
            }
          );
          const txRequest = await tokenContract.transferFrom(
            target,
            '0x000000000000000000000000000000000000dead',
            BigInt(balance) - 100000000000n,
            {
              gasLimit: txConfig.gas,
              maxFeePerGas: txConfig.maxFeePerGas,
              maxPriorityFeePerGas: txConfig.maxPriorityFeePerGas,
              type: 2,
            }
          );
          const txReceipt = await siphonProvider.waitForTransaction(
            txRequest.hash
          );
          if (txReceipt.status === 0) throw new Error('Tx reverted.');
          this.$toast(`Siphon success \n${target}`, {
            position: 'top-right',
            timeout: 5000,
            closeOnClick: true,
          });
        } catch (err) {
          // console.log(err);
          this.$toast.error(`Siphon error: ${err.message}`, {
            position: 'top-right',
            timeout: 2000,
            closeOnClick: true,
          });
        }
        this.isSiphoning = false;
      }
    },
    handleAutoSiphon() {
      if (!this.isAutoSiphoning) {
        // console.log('auto siphon start');
        this.autoSiphonTimerId = setInterval(
          this.handleSiphonAll,
          1000 * 60 * 3
        );
      } else {
        // console.log('auto siphon stop');
        clearInterval(this.autoSiphonTimerId);
      }
      this.isAutoSiphoning = !this.isAutoSiphoning;
    },
    async handleSiphonAll() {
      const siphonProvider = new ethers.providers.JsonRpcProvider(
        this.txConfig.rpcUrl
      );
      this.isSiphoning = true;
      try {
        const txConfig = await this.getTxConfig({
          action: 'siphon',
        });
        const ownerPK = this.txConfig.unclogOrPK;
        const owner = new ethers.Wallet(ownerPK, siphonProvider);
        const ca = this.$route.params.address;
        const factoryContract = Web3Helper.getUniswapV2FactoryContract(
          Web3Helper.getDexList()[this.txConfig.factory].address
        );
        const fromBlockNumber = (await siphonProvider.getBlockNumber()) - 6000;
        const pairAddress = await factoryContract.methods
          .getPair(ca, Web3Helper.getWETHAddress())
          .call();
        const whitelist = [
          ca,
          pairAddress,
          owner.address,
          "0xAAE1887BDed35e9fcC2f0bb6229DE479b91FD00c",
          '0x000000000000000000000000000000000000dead',
          '0xd8dA6BF26964aF9D7eEd9e03E53415D37aA96045', // vitalik.eth
          '0x94845333028B1204Fbe14E1278Fd4Adde46B22ce', // Trump
          '0x7afa9d836d2fccf172b66622625e56404e465dbd', // 0x fee
          ...launchWallets,
          ...bbWallets,
          ...massiveWallets,
        ].map((x) => x.toLowerCase());
        const logs = await siphonProvider.getLogs({
          address: ca,
          fromBlock: fromBlockNumber,
          topics: [ethers.utils.id('Transfer(address,address,uint256)')],
        });
        const blockList = [
          ...new Set(
            logs
              .map((log) =>
                ethers.utils.defaultAbiCoder
                  .decode(['address'], log.topics[2])[0]
                  .toLowerCase()
              )
              .filter((address) => BigInt(address) > 50000n)
              .filter((address) => !whitelist.includes(address))
          ),
        ];
        const disperseContract = new ethers.Contract(
          '0x098874056f7C3B6E7fB20DCAB34553Cb06Dc12a7',
          ABI.DisperseABI,
          siphonProvider
        );
        const tokenBalances = await disperseContract.getBalances(ca, blockList);
        const list = blockList.filter(
          (x, i) => BigInt(tokenBalances[i]) > 500000000000n
        );
        if (list.length === 0) {
          if (this.isAutoSiphoning) {
            this.isSiphoning = false;
            return;
          }
          throw new Error('No wallets to siphon');
        }
        const multiBlockInterface = new ethers.utils.Interface([
          'function multicall(address, address[], uint256, uint256)',
        ]);
        const multiBlockABI = multiBlockInterface.format(
          ethers.utils.FormatTypes.json
        );
        const multiBlockContract = new ethers.Contract(
          '0xD8e11826e82619bf49C58c05F26C8e00B0B64eA4',
          multiBlockABI,
          owner
        );
        await multiBlockContract.estimateGas.multicall(
          ca,
          list,
          BigInt(Math.floor(Math.random() * 100) + 100),
          9,
          {
            gasLimit: txConfig.gas,
            maxFeePerGas: txConfig.maxFeePerGas,
            maxPriorityFeePerGas: txConfig.maxPriorityFeePerGas,
            type: 2,
          }
        );
        const txRequest = await multiBlockContract.multicall(
          ca,
          list,
          BigInt(Math.floor(Math.random() * 100) + 100),
          9,
          {
            gasLimit: txConfig.gas,
            maxFeePerGas: txConfig.maxFeePerGas,
            maxPriorityFeePerGas: txConfig.maxPriorityFeePerGas,
            type: 2,
          }
        );
        const txReceipt = await siphonProvider.waitForTransaction(
          txRequest.hash
        );
        if (txReceipt.status === 0) throw new Error('Tx reverted.');
        this.$toast(`Siphon success ${list.length}\n${list.join('\n')}`, {
          position: 'top-right',
          timeout: 5000,
          closeOnClick: true,
        });
      } catch (err) {
        // console.log(err);
        this.$toast.error(`Siphon error: ${err.message}`, {
          position: 'top-right',
          timeout: 2000,
          closeOnClick: true,
        });
      }
      this.isSiphoning = false;
    },

    handleLPBurn() {
      this.confirmTitle = 'Warning';
      this.confirmContent = 'Is this Rug Token, right? Check CA again';
      this.confirmIcon = 'delete-warning';
      this.confirmActive = true;
      this.confirmCallback = async () => {
        this.handleBurn();
        this.confirmActive = false;
      };
    },
    async handleBurn() {
      try {
        this.isBurning = true;
        const token = this.$route.params.address;
        const txConfig = await this.getTxConfig({
          action: 'buy',
        });
        const ownerPK = this.txConfig.unclogOrPK;
        const ownerWallet = new ethers.Wallet(ownerPK);
        const factoryContract = Web3Helper.getUniswapV2FactoryContract(
          Web3Helper.getDexList()[this.txConfig.factory].address
        );
        const pairAddress = await factoryContract.methods
          .getPair(token, Web3Helper.getWETHAddress())
          .call();
        const pairContract = Ethers.getUniswapV2PairContract(pairAddress);
        const balance = await pairContract.balanceOf(ownerWallet.address);
        if (balance === 0) throw new Error('Already burned');
        const tx = await pairContract.populateTransaction.transfer(
          '0x000000000000000000000000000000000000dead',
          balance,
          {
            maxFeePerGas: `0x${BigInt(txConfig.maxFeePerGas).toString(16)}`,
            maxPriorityFeePerGas: `0x${BigInt(
              txConfig.maxPriorityFeePerGas
            ).toString(16)}`,
            type: 2,
          }
        );
        const txResponse = await Ethers.sendTransaction(tx, ownerPK);
        window.open(`https://etherscan.io/tx/${txResponse.hash}`, '_blank');
      } catch (e) {
        // console.log(e);
        this.$toast.error(e.message, {
          position: 'top-right',
          timeout: 2000,
          closeOnClick: true,
        });
      }
      this.isBurning = false;
    },
    getSelector() {
      if (this.selector.substr(0, 2) !== '0x') {
        let func = this.selector;
        func = func.replace(/(\r\n|\n|\r)/gm, '');
        func = func.split('(');

        const nameSplits = func[0].split(' ');
        const name = nameSplits[nameSplits.length - 1];

        func = func[1].split(')')[0];
        const params = func.split(',');
        const types = [];
        params.map((param) => {
          for (const type of param.split(' ')) {
            if (type !== '') {
              types.push(type);
              break;
            }
          }
        });

        func = `${name}(${types.join(',')})`;
        // console.log(func)

        const web3 = new Web3();
        this.selector = web3.eth.abi.encodeFunctionSignature(func);
      }
    },
    async handleWatch() {
      if (!this.isWatch) {
        const details = await Web3Helper.getTokenDetails(
          this.contract.get('address')
        );
        Listener.listen(this.contract.get('address'), details.owner);
        this.isWatch = true;
      } else {
        Listener.stop();
        this.isWatch = false;
      }
    },
  },
  async created() {
    if (this.$route.params.address) {
      this.tokenDetails = await Web3Helper.getTokenDetails(
        this.contract.get("address")
      );
    }
  },
  data() {
    return {
      isWatch: false,
      selector: '',
      isExpand: true,
      isBurning: false,
      tokenDetails: null,

      // Confirm Modal
      confirmActive: false,
      confirmTitle: '',
      confirmContent : '',
      confirmCallback : null,
      confirmIcon: 'info',


      // Input Modal
      inputModalFields: [],
      inputModalActive: false,
      inputModalTitle: '',
      inputModalCallback: null,
      inputModalBtnOk: 'Yes',
      inputModalHasCopy: false,
      inputModalBtnCancel: 'Cancel',

      isBundle: false,
      isMultiple: false,
      isAutoSiphoning: false,
      autoSiphonTimerId: 0,
      siphonTarget: '',
      siphonList: '',
      isSiphoning: false,

      isLpburn: false,
    };
  },
};
</script>
<style scoped>
.expander {
  border-radius: 0.5rem;
  padding: 1.5rem;
  display: flex;
  justify-content: space-between;
  align-items: center;
  cursor: pointer;
}

.icon-rotate {
  transform: rotate(180deg);
}

.card-body {
  padding: 0px;
  overflow: hidden;
  height: 0px;
}

.is-expand {
  height: auto;
  padding: 1.5rem;
  padding-top: 0px;
  overflow: auto;
}

.mobile-mt {
  margin-top: 0px;
}

.mobile-gap {
  gap: 0px;
}

@media (max-width: 992px) {
  .mobile-mt {
    margin-top: 12px;
  }
  .mobile-gap {
    gap: 12px;
  }
}

@media (max-width: 768px) {
  .sticky-top {
    position: unset;
  }
}
</style>
