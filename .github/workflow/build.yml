#include <Geode/Geode.hpp>
#include <Geode/loader/SettingV3.hpp>
#include <Geode/ui/Popup.hpp>
#include <Geode/binding/Slider.hpp>
#include <Geode/binding/FMODAudioEngine.hpp>
#include <Geode/modify/CCScheduler.hpp>
#include <Geode/modify/PlayLayer.hpp>
#include <Geode/modify/GJBaseGameLayer.hpp>
#include <Geode/modify/PlayerObject.hpp>
#include <cmath>
#include <algorithm>

using namespace geode::prelude;

namespace mod_state {
    inline bool inPlayLayer = false;
    inline bool speedhackUsedThisAttempt = false;
}

static float getEffectiveSpeed() {
    if (!Mod::get()->getSettingValue<bool>("speedhack-enabled")) return 1.0f;
    if (Mod::get()->getSettingValue<bool>("only-in-playlayer") && !mod_state::inPlayLayer) return 1.0f;
    return std::clamp(static_cast<float>(Mod::get()->getSettingValue<double>("speedhack-scale")), 0.1f, 2.0f);
}

static void syncAudioPitch() {
    auto fmod = FMODAudioEngine::sharedEngine();
    if (!fmod || !fmod->m_system) return;
    FMOD::ChannelGroup* masterGroup = nullptr;
    if (fmod->m_system->getMasterChannelGroup(&masterGroup) != FMOD_OK || !masterGroup) return;
    bool sync = Mod::get()->getSettingValue<bool>("sync-audio");
    float pitch = sync ? getEffectiveSpeed() : 1.0f;
    masterGroup->setPitch(pitch);
}

// Interfaz flotante dentro del juego para ajustar el Speedhack
class SpeedhackPopup : public geode::Popup {
protected:
    CCLabelBMFont* m_speedLabel = nullptr;
    Slider* m_slider = nullptr;
    CCMenuItemToggler* m_enabledToggle = nullptr;

    static constexpr float MIN_SPEED = 0.10f;
    static constexpr float MAX_SPEED = 2.00f;

    bool init() {
        if (!Popup::init(360.f, 215.f)) return false;
        this->setTitle("Speedhack UI (2.2081)");
        this->setID("speedhack-popup"_spr);

        float currentSpeed = std::clamp(static_cast<float>(Mod::get()->getSettingValue<double>("speedhack-scale")), MIN_SPEED, MAX_SPEED);
        bool isEnabled = Mod::get()->getSettingValue<bool>("speedhack-enabled");

        m_speedLabel = CCLabelBMFont::create(fmt::format("{:.2f}x", currentSpeed).c_str(), "bigFont.fnt");
        m_speedLabel->setScale(0.75f);
        m_speedLabel->setPosition({ m_size.width / 2.f, m_size.height - 58.f });
        m_mainLayer->addChild(m_speedLabel);

        m_slider = Slider::create(this, menu_selector(SpeedhackPopup::onSliderChanged), 0.85f);
        m_slider->setPosition({ m_size.width / 2.f, m_size.height - 92.f });
        m_slider->setValue((currentSpeed - MIN_SPEED) / (MAX_SPEED - MIN_SPEED));
        m_mainLayer->addChild(m_slider);

        // Botones rápidos para bajar la velocidad al instante
        auto presetMenu = CCMenu::create();
        presetMenu->setPosition({ m_size.width / 2.f, m_size.height - 130.f });
        presetMenu->setLayout(RowLayout::create()->setGap(8.f));
        for (float val : { 0.25f, 0.50f, 0.75f, 1.00f }) {
            auto spr = ButtonSprite::create(fmt::format("{:.2f}x", val).c_str(), "goldFont.fnt", "GJ_button_04.png", 0.65f);
            auto btn = CCMenuItemSpriteExtra::create(spr, this, menu_selector(SpeedhackPopup::onPresetClicked));
            btn->setTag(static_cast<int>(std::round(val * 100.f)));
            presetMenu->addChild(btn);
        }
        presetMenu->updateLayout();
        m_mainLayer->addChild(presetMenu);

        // Toggles de activación y sincronización de audio
        auto toggleMenu = CCMenu::create();
        toggleMenu->setPosition({ 40.f, 42.f });

        m_enabledToggle = CCMenuItemToggler::createWithStandardSprites(this, menu_selector(SpeedhackPopup::onToggleEnabled), 0.75f);
        m_enabledToggle->toggle(isEnabled);
        m_enabledToggle->setPosition({ 0.f, 0.f });
        toggleMenu->addChild(m_enabledToggle);

        auto enabledLbl = CCLabelBMFont::create("Speedhack Activo", "bigFont.fnt");
        enabledLbl->setAnchorPoint({ 0.f, 0.5f });
        enabledLbl->setScale(0.36f);
        enabledLbl->setPosition({ 20.f, 0.f });
        toggleMenu->addChild(enabledLbl);

        auto audioToggle = CCMenuItemToggler::createWithStandardSprites(this, menu_selector(SpeedhackPopup::onToggleAudio), 0.75f);
        audioToggle->toggle(Mod::get()->getSettingValue<bool>("sync-audio"));
        audioToggle->setPosition({ 175.f, 0.f });
        toggleMenu->addChild(audioToggle);

        auto audioLbl = CCLabelBMFont::create("Audio Sync", "bigFont.fnt");
        audioLbl->setAnchorPoint({ 0.f, 0.5f });
        audioLbl->setScale(0.36f);
        audioLbl->setPosition({ 195.f, 0.f });
        toggleMenu->addChild(audioLbl);

        m_mainLayer->addChild(toggleMenu);
        return true;
    }

    void setSpeedValue(float speed) {
        float clamped = std::clamp(speed, MIN_SPEED, MAX_SPEED);
        Mod::get()->setSettingValue<double>("speedhack-scale", static_cast<double>(clamped));
        if (m_speedLabel) {
            m_speedLabel->setString(fmt::format("{:.2f}x", clamped).c_str());
        }
        if (m_slider) {
            m_slider->setValue((clamped - MIN_SPEED) / (MAX_SPEED - MIN_SPEED));
        }
        syncAudioPitch();
    }

    void onSliderChanged(CCObject*) {
        if (!m_slider) return;
        float t = std::clamp(m_slider->getValue(), 0.f, 1.f);
        float raw = MIN_SPEED + t * (MAX_SPEED - MIN_SPEED);
        float snapped = std::round(raw * 20.f) / 20.f;
        this->setSpeedValue(snapped);
    }

    void onPresetClicked(CCObject* sender) {
        float val = static_cast<float>(sender->getTag()) / 100.f;
        this->setSpeedValue(val);
    }

    void onToggleEnabled(CCObject* sender) {
        auto toggler = static_cast<CCMenuItemToggler*>(sender);
        bool nextState = !toggler->isToggled();
        Mod::get()->setSettingValue<bool>("speedhack-enabled", nextState);
        syncAudioPitch();
    }

    void onToggleAudio(CCObject* sender) {
        auto toggler = static_cast<CCMenuItemToggler*>(sender);
        bool nextState = !toggler->isToggled();
        Mod::get()->setSettingValue<bool>("sync-audio", nextState);
        syncAudioPitch();
    }

public:
    static SpeedhackPopup* create() {
        auto ret = new SpeedhackPopup();
        if (ret && ret->init()) {
            ret->autorelease();
            return ret;
        }
        CC_SAFE_DELETE(ret);
        return nullptr;
    }
};

// Escucha la tecla configurada en los ajustes de Geode para abrir/cerrar la interfaz
$on_mod(Loaded) {
    listenForKeybindSettingPresses("open-ui-key", [](Keybind const& keybind, bool down, bool repeat, double timestamp) {
        if (!down || repeat) return;
        auto scene = CCDirector::sharedDirector()->getRunningScene();
        if (!scene) return;
        if (auto existing = scene->getChildByID("speedhack-popup"_spr)) {
            existing->removeFromParent();
            return;
        }
        SpeedhackPopup::create()->show();
    });
}

class $modify(ModScheduler, CCScheduler) {
    void update(float dt) {
        float speed = getEffectiveSpeed();
        if (mod_state::inPlayLayer && std::fabs(speed - 1.0f) > 0.001f) {
            mod_state::speedhackUsedThisAttempt = true;
        }
        CCScheduler::update(dt * speed);
    }
};

class $modify(ModBaseGameLayer, GJBaseGameLayer) {
    void update(float dt) {
        float gravScale = static_cast<float>(Mod::get()->getSettingValue<double>("physics-gravity-scale"));
        if (m_player1 && std::fabs(gravScale - 1.0f) > 0.01f) {
            m_player1->m_gravityMod = gravScale;
        }
        GJBaseGameLayer::update(dt);
    }
};

class $modify(ModPlayLayer, PlayLayer) {
    struct Fields {
        CCLabelBMFont* hudLabel = nullptr;
        float fpsTimer = 0.0f;
        int frameCounter = 0;
        int currentFps = 0;
    };

    bool init(GJGameLevel* level, bool useReplay, bool dontCreateObjects) {
        if (!PlayLayer::init(level, useReplay, dontCreateObjects)) return false;
        auto winSize = CCDirector::sharedDirector()->getWinSize();
        mod_state::inPlayLayer = true;
        mod_state::speedhackUsedThisAttempt = false;
        syncAudioPitch();
        if (Mod::get()->getSettingValue<bool>("hud-enabled")) {
            float scale = static_cast<float>(Mod::get()->getSettingValue<double>("hud-scale"));
            auto label = CCLabelBMFont::create("GD 2.2081", "bigFont.fnt");
            label->setAnchorPoint(ccp(0.0f, 1.0f));
            label->setPosition(ccp(10.0f, winSize.height - 10.0f));
            label->setScale(0.38f * scale);
            label->setOpacity(210);
            label->setID("custom-hud-label"_spr);
            this->addChild(label, 100);
            m_fields->hudLabel = label;
        }
        return true;
    }

    void postUpdate(float dt) {
        PlayLayer::postUpdate(dt);
        if (m_fields->hudLabel) {
            m_fields->frameCounter++;
            m_fields->fpsTimer += dt;
            if (m_fields->fpsTimer >= 0.5f) {
                m_fields->currentFps = static_cast<int>(m_fields->frameCounter / m_fields->fpsTimer);
                m_fields->frameCounter = 0;
                m_fields->fpsTimer = 0.0f;
            }
            std::string hudText = fmt::format("{:.2f}x", getEffectiveSpeed());
            hudText += " | " + fmt::format("{} FPS", m_fields->currentFps);
            hudText += " | " + fmt::format("Att {}", m_attempts);
            hudText += " | " + fmt::format("{:.1f}%", this->getCurrentPercent());
            m_fields->hudLabel->setString(hudText.c_str());
        }
    }

    void levelComplete() {
        if (mod_state::speedhackUsedThisAttempt && Mod::get()->getSettingValue<bool>("speedhack-safe-mode")) {
            Notification::create("Safe Mode (Speedhack): progreso no guardado", NotificationIcon::Warning)->show();
            this->resetLevel();
            return;
        }
        PlayLayer::levelComplete();
    }

    void resetLevel() {
        PlayLayer::resetLevel();
        mod_state::speedhackUsedThisAttempt = false;
    }

    void onQuit() {
        mod_state::inPlayLayer = false;
        syncAudioPitch();
        PlayLayer::onQuit();
    }

};
